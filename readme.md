## SPRING CLOUD GATEWAY PROJECT TO WORK AS THE ENDPOINT FOR MICROSERVICE ROUTING

### Add the Spring Cloud Gateway Dependency

### Add the port mapping to the WEB SERVICE port mapping

### Add the route mapping to resources/application.yaml

spring:
    cloud:
        gateway:
            server:
                webmvc:
                    routes:
                    - id: api-ms-one
                    uri:
                    - http://localhost:8081
                    predicates:
                    - Path=/api/v1/*