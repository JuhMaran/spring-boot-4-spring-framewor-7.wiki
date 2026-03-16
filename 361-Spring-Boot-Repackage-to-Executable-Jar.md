## Spring Boot Repackage to Executable Jar

O **Spring Boot Maven Plugin** possui diversos **goals**:

* `repackage`
* `run`
* `start`
* `stop`
* `build-image`
* `build-info`
* `help`
* `aot`

O goal mais importante para empacotamento é:

```
spring-boot:repackage
```

Esse goal transforma um **jar comum** em um **jar executável**.

## Configuração herdada do Parent POM

No Spring Boot, essa configuração é herdada automaticamente do:

```
spring-boot-starter-parent
```

Exemplo:

```xml
<plugin>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-maven-plugin</artifactId>
 <executions>
  <execution>
   <id>repackage</id>
   <goals>
    <goal>repackage</goal>
   </goals>
  </execution>
 </executions>
</plugin>
```

Isso significa que sempre que a fase:

```
package
```

é executada, o goal `repackage` também será executado.

Fluxo:

```mermaid
flowchart LR
A[package] --> B[spring-boot:repackage]
B --> C[Executable Fat Jar]
```