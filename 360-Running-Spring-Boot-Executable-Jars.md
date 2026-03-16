## Executando Spring Boot Executable Jars

Para executar um jar Spring Boot:

```bash
java -jar spring-7-rest-mvc-0.0.1-SNAPSHOT.jar
```

## Executando com perfil ativo

Caso a aplicação utilize perfis Spring:

```bash
java -jar spring-7-rest-mvc-0.0.1-SNAPSHOT.jar --spring.profiles.active=localmysql
```

Também é possível definir via JVM property:

```bash
java -Dspring.profiles.active=localmysql -jar spring-7-rest-mvc-0.0.1-SNAPSHOT.jar
```

## Encerrando a aplicação

Durante execução via terminal:

```
CTRL + C
```

interrompe a aplicação.