_Configuração do Spring para Docker_

### Problema principal

Dentro do Docker:

* Containers rodam em uma **bridge network**
* Não conseguem acessar `localhost` do host

### Impacto

Configurações como:

```properties
spring.security.oauth2.resourceserver.jwt.issuer-uri=http://localhost:9000
```

**não funcionarão dentro do Docker**

### Solução

Usar o nome do container como hostname:

```text
http://auth-server:9000
```

### Diagrama de comunicação

```mermaid
graph TD
    Gateway --> AuthServer
    Gateway --> RestMVC
    Gateway --> Reactive
    Gateway --> ReactiveMongo

    RestMVC --> AuthServer
    Reactive --> AuthServer
    ReactiveMongo --> AuthServer
```

### Override via variável de ambiente

```bash
SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI=http://auth-server:9000
```

* Variáveis de ambiente sobrescrevem `application.properties`
* Essencial para execução em Docker