## Executando Spring Boot com Maven

O plugin também permite executar a aplicação diretamente com Maven.

Comando:

```bash
./mvnw spring-boot:run
```

Esse comando:

1. compila o projeto
2. inicia a aplicação Spring Boot

## Definindo perfil no Maven

No `pom.xml`:

```xml
<properties>
    <spring-boot.run.profiles>localmysql</spring-boot.run.profiles>
</properties>
```

Assim, ao executar:

```bash
./mvnw spring-boot:run
```

o perfil `localmysql` será ativado automaticamente.