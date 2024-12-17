## 개요

### **설명**

- 허브 간 배송 경로에 **배송 담당자**를 배정하는 로직.
- **허브 개수**: 17개
- **허브 배송 담당자**: 총 10명
    - 배송 담당자가 제한된 상황에서 출발 허브와 도착 허브 간의 배송 요청을 처리해야 함.

### **트러블슈팅 목적**

- 기존의 **순차적 배정** 방식으로 인한 문제를 해결하고, **묶음 배송 처리**를 도입하여 시스템 성능과 효율을 개선.
<br>

## 문제 증상

### **문제 내용**

1. **담당자 부족 문제**
    - 17개의 허브에 대해 10명의 배송 담당자를 순차적으로 배정하면서 일부 허브는 **담당자 배정이 지연**됨.
2. **비효율적 리소스 활용**
    - 각 배송 경로에 **개별적으로 담당자 배정** 시도 →동일 경로에서도 매번 새로운 배정 로직 실행.
3. **시스템 부하와 대기 시간 증가**
    - 배송 요청이 많아질수록 **DB 접근**과 **API 호출**이 불필요하게 많아져 시스템 부하 발생.
4. **상태 혼선**
    - 이미 배정된 담당자가 있는 경로에서도 중복 배정 시도가 일어나거나, 대기 시간이 초과되었는지 확인하는 로직이 부족함.
<br>

## 원인 분석

### 기존 로직: 순차적 배정

```java
// 기존 순차 배정 로직 (배송 경로 당 개별 처리)
for (DeliveryRoute route : pendingRoutes) {
    DeliveryManager manager = findAvailableManager(route.getStartHubId());
    route.assignManager(manager.getId());
    deliveryRouteRepository.save(route);
}
```

- **순차 처리**:
    - **각 경로마다 배송 담당자를 조회하고 배정** → 동일한 출발지와 도착지를 가진 경로도 중복 배정 처리됨.
- **DB I/O 과다**:
    - 매번 배정 시마다 **DB에 개별적으로 저장** → 트랜잭션 비용 증가.
- **담당자 재활용 미흡**:
    - 동일 경로의 기존 담당자를 재사용하지 않고 **새로운 담당자 배정** 시도.
- **확장성 한계**:
    - 요청 수가 늘어나면 시스템의 **응답 시간이 급격히 증가**.
<br>

## 해결 방안

### 묶음 배송 처리 및 스케줄링 도입

### **주요 개선점**

1. **경로 그룹화**
    - 출발 허브와 도착 허브를 기준으로 배송 경로를 **그룹화**하여 한 번에 처리.
2. **담당자 재사용**
    - 동일 경로에 대해 이미 배정된 담당자가 있다면 **재사용**하여 중복 배정을 방지.
3. **대기 시간 초과 로직 추가**
    - 대기 시간이 초과된 경로는 새로운 담당자를 배정.
4. **스케줄링 도입**
    - **10분마다** 배정되지 않은 배송 경로에 대해 자동으로 담당자를 배정.
    - 실시간 배정 부하를 줄이고 시스템 안정성 개선.

### 개선된 핵심 로직

1. **경로 그룹화 및 담당자 재사용 로직**

```java
public void assignManagersForPendingRoutes() {
    List<DeliveryRoute> pendingRoutes = deliveryRouteRepository.findPendingRoutes();

    // 경로를 출발/도착 허브 기준으로 그룹화
    Map<RouteKey, List<DeliveryRoute>> groupedRoutes = pendingRoutes.stream()
            .collect(Collectors.groupingBy(route -> new RouteKey(route.getStartHubId(), route.getEndHubId())));

    groupedRoutes.forEach((routeKey, routes) -> {
        Long assignedManagerId = findAssignedManagerForRoute(routeKey);

        if (assignedManagerId != null && !hasExceededWaitingTime(routes)) {
            assignExistingManagerToRoutes(routes, assignedManagerId);
        } else {
            assignManagerToGroupedRoutes(routeKey, routes);
        }
    });
}
```

2. **라운드 로빈 방식으로 담당자 배정**

```java
private void assignManagerToGroupedRoutes(RouteKey routeKey, List<DeliveryRoute> routes) {
    List<DeliveryManagerResponse> availableManagers = findAvailableManagers();

    if (availableManagers.isEmpty()) {
        log.info("No available delivery managers. Routes remain in PENDING state.");
        return;
    }

    AtomicInteger index = new AtomicInteger(0);

    routes.forEach(route -> {
        DeliveryManagerResponse assignedManager = availableManagers.get(index.getAndIncrement() % availableManagers.size());
        route.assignManager(assignedManager.id());

        log.info("Assigned manager {} to route {} -> {}", 
                assignedManager.id(), route.getStartHubId(), route.getEndHubId());
        updateManagerHub(assignedManager, route);
        sendSlackEvent(route, assignedManager);
    });
}
```

3. **스케줄링을 통한 담당자 배정 로직**

```java
@Scheduled(fixedRateString = "${scheduler.delivery-assignment.interval}")
public void assignManagersToPendingRoutes() {
    try {
        log.info("Starting scheduled task to assign delivery managers.");
        deliveryManagerService.assignManagersForPendingRoutes();
        log.info("Completed scheduled task for assigning delivery managers.");
    } catch (Exception e) {
        log.error("Error occurred during delivery manager assignment: {}", e.getMessage(), e);
    }
}
```
<br>

## 결론 및 향후 개선 방안

### **결론**

- **경로 그룹화** 및 **묶음 처리** 도입을 통해 담당자 배정 로직의 성능과 효율이 크게 개선되었습니다.
- 기존에 발생하던 **대기 시간 증가** 및 **담당자 부족 문제**를 해결하면서 시스템 부하를 최소화했습니다.

### **향후 개선 방안**

1. **비동기 처리**:
    - 비동기 배치 처리를 통해 실시간성을 강화.
2. **모니터링 시스템**:
    - 담당자 배정 상황과 대기 시간을 실시간으로 모니터링.

<br>
