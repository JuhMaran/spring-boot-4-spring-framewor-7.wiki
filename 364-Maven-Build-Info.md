## Maven Build Info

Outro recurso do **Spring Boot Maven Plugin** é o goal:

```
spring-boot:build-info
```

Esse goal gera informações sobre o build e as inclui no artefato final.

Arquivo gerado:

```
META-INF/build-info.properties
```

Exemplo:

```properties
build.artifact=spring-7-rest-mvc
build.group=guru.springframework
build.name=spring-7-rest-mvc
build.time=2026-03-16T15:05:00.645Z
build.version=0.0.1-SNAPSHOT
```

## Configuração no `pom.xml`

```xml
<plugin>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-maven-plugin</artifactId>
 <executions>
  <execution>
   <goals>
    <goal>build-info</goal>
   </goals>
  </execution>
 </executions>
</plugin>
```

## Uso com Spring Boot Actuator

Quando **Spring Boot Actuator** está habilitado, o endpoint:

```
/actuator/info
```

pode expor essas informações.

Exemplo de uso:

* verificar versão implantada
* auditoria de builds
* troubleshooting em ambientes de produção
