Execução:

```bash
docker run --name reactive -d -p 8082:8082 \
-e SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI=http://auth-server:9000 \
--link auth-server:auth-server \
spring-7-reactive:0.0.1-SNAPSHOT
```

Gateway atualizado com novo link:

```bash
--link reactive:reactive
```