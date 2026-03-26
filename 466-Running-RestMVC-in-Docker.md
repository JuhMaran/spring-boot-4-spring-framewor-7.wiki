### Execução inicial

```bash
docker run --name rest-mvc -d -p 8081:8080 \
-e SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI=http://auth-server:9000 \
--link auth-server:auth-server \
spring-7-rest-mvc:0.0.1-SNAPSHOT
```

### Fluxo de autenticação

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant AuthServer
    participant RestMVC

    Client->>Gateway: Solicita token
    Gateway->>AuthServer: Requisição OAuth2
    AuthServer-->>Gateway: JWT
    Gateway-->>Client: JWT

    Client->>Gateway: Requisição com JWT
    Gateway->>RestMVC: Encaminha requisição
    RestMVC->>AuthServer: Valida JWT
    AuthServer-->>RestMVC: Chaves públicas
    RestMVC-->>Client: Resposta
```