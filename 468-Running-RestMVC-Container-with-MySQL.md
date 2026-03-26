Execução com overrides:

```bash
docker run --name rest-mvc -d -p 8081:8080 \
-e SPRING_PROFILES_ACTIVE=localmysql \
-e SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI=http://auth-server:9000 \
-e SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/restdb \
-e SERVER_PORT=8080 \
--link auth-server:auth-server \
--link mysql:mysql \
spring-7-rest-mvc:0.0.1-SNAPSHOT
```

### Pontos importantes

* Override da URL do datasource
* Uso de profile `localmysql`
* Comunicação via hostname `mysql`