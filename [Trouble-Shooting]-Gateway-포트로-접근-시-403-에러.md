## 개요

### **설명**
- Spring Cloud Gateway를 사용하는 과정에서 발생한 문제를 해결하는 트러블슈팅 사례입니다. <br>
- Gateway 설정에서 잘못된 라우팅 경로로 인해 403 에러가 발생했던 문제를 분석하고 해결한 내용을 공유합니다.


### **트러블슈팅 목적**
- Gateway 포트로 접근 시에도 모든 기능이 정상적으로 동작하도록 설정을 수정하고 문제를 해결

<br>

## 문제 증상

### **문제 내용**

- 각 모듈의 개별 포트로 접근할 때는 정상적으로 동작하지만, Gateway 포트를 통해 접근할 때 403 에러가 발생하는 문제가 있었습니다.
<br>

## 원인 분석

- Gateway의 application.yml 파일에서 user-service의 라우팅 경로가 /api/**로 설정되어 있었습니다.
- 이로 인해 모든 URL 요청이 user-service로 전달되었고, 다른 서비스와의 라우팅이 정상적으로 이루어지지 않았습니다.

<br>

## 해결 방안

- application.yml 파일에서 user-service의 라우팅 경로를 수정하여 요청 경로를 명확히 구분하도록 변경하였습니다.
    - 기존
    
    ```java
    cloud:
      gateway:
        routes:  # Spring Cloud Gateway의 라우팅 설정
          - id: auth-service
            uri: lb://user-service
            predicates:
              - Path=/api/**
          - id: hub-service
            uri: lb://hub-service
            predicates:
              - Path=/api/areas/**, /api/hubs/**, /api/hub-transfers/**
    ```
    
   - 바꾼 코드
   ```cloud:
	gateway:
	  routes:  # Spring Cloud Gateway의 라우팅 설정
	    - id: auth-service
	      uri: lb://user-service
	      predicates:
	        - Path=/api/users/**, /api/auth/**, /api/hub-managers/**, /api/delivery-managers/**
	    - id: hub-service
	      uri: lb://hub-service
	      predicates:
	        - Path=/api/areas/**, /api/hubs/**, /api/hub-transfers/** ```

<br>

## 결론 및 향후 개선 방안

### **결론**

- Gateway 포트로 접근해도 정상 동작하게 되었습니다.
- 사소한 부분이지만 큰 결과로 이어지는 것을 느꼈습니다.


<br>
