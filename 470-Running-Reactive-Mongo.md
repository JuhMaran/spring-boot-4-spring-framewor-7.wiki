### Execução do MongoDB

```bash
docker run -d --name mongo \
-e MONGO_INITDB_ROOT_USERNAME=root \
-e MONGO_INITDB_ROOT_PASSWORD=example \
-p 27017:27017 mongo
```

### Execução do serviço Reactive Mongo

```bash
docker run --name reactive-mongo -d \
-e SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI=http://auth-server:9000 \
-e SFG_MONGOHOST=mongo \
-e SERVER_PORT=8080 \
--link auth-server:auth-server \
--link mongo:mongo \
spring-7-reactive-mongo:0.0.1-SNAPSHOT
```

### Problemas resolvidos

* Host incorreto (`localhost` → `mongo`)
* Falta de rebuild da imagem
* Porta incorreta (ajustada para `8080`)