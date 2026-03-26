Após alterações, é necessário rebuild da imagem:

```bash
./mvnw clean package spring-boot:build-image
```

Execução:

```bash
docker run --name gateway -d -p 8080:8080 \
-e SPRING_PROFILES_ACTIVE=docker \
--link auth-server:auth-server \
spring-7-gateway:0.0.1-SNAPSHOT
```

Validação:

* Obtenção de JWT via gateway (Postman)