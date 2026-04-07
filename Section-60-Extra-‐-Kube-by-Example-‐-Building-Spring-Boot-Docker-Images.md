522. [Introduction to Kube by Example](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/522-Introduction-to-Kube-by-Example)
523. [KBE - Cours Introduction](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/523-Cours-Introduction)
524. [KBE - Setting Up Your Develpment Environment](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/524-Setting-Up-Your-Develpment-Environment)
525. [KBE - Introduction](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/525-KBE-%E2%80%90-Introduction)
526. [KBE - Spring Boot Project Code Review](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/526-Spring-Boot-Project-Code-Review)
527. [KBE - Creating Docker File](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/527-Creating-Docker-File)
528. [KBE - Building and Running Docker Image](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/528-Building-and-Running-Docker-Image)
529. [KBE - Introduction - Building Layered Image](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/529-Introduction-%E2%80%90-Building-Layered-Image)

## 530. KBE - Overview and Maven Configuration

_Visão Geral e Configuração do Maven_

Docker constrói imagens em camadas imutáveis.

O Spring Boot permite separar essas camadas:

- dependencies
- spring-boot-loader
- snapshot-dependencies
- application

### Configuração no Maven

Adicionar ao `spring-boot-maven-plugin`:

```xml
<configuration>
    <layers>
        <enabled>true</enabled>
    </layers>
</configuration>
```

### Dockerfile (Java 11)

```
FROM openjdk:11-jre-slim

ENV JAVA_OPTS " -Xms512m -Xmx512m -Djava.security.egd=file:/dev/./urandom"

WORKDIR application

COPY ../../../target/kbe-rest-brewery-0.0.1-SNAPSHOT.jar ./

ENTRYPOINT ["java", "-jar", "kbe-rest-brewery-0.0.1-SNAPSHOT.jar"]
```

### Dockerfile (Java 25)

```
FROM eclipse-temurin:25-jre-jammy
LABEL authors="Juliane Maran"

ENV JAVA_OPTS=" -Xms512m -Xmx512m -Djava.security.egd=file:/dev/./urandom"

WORKDIR application

COPY ../../../target/kbe-rest-brewery-0.0.1-SNAPSHOT.jar ./

ENTRYPOINT ["java", "-jar", "kbe-rest-brewery-0.0.1-SNAPSHOT.jar"]
```

## 531. KBE - Multi-Stage Docker File

_Dockerfile Multi-Stage_

Uso de **multi-stage build** para extrair camadas do JAR.

### Dockerfile

```
FROM openjdk:11-jre-slim as builder
WORKDIR application
ADD target/kbe-rest-brewery-0.0.1-SNAPSHOT.jar ./
RUN java -Djarmode=layertools -jar kbe-rest-brewery-0.0.1-SNAPSHOT.jar extract

FROM openjdk:11-jre-slim

WORKDIR application
COPY --from=builder application/dependencies/ ./
COPY --from=builder application/spring-boot-loader/ ./
COPY --from=builder application/snapshot-dependencies/ ./
COPY --from=builder application/application/ ./
ENTRYPOINT ["java", "-Djava.security.egd=file:/dev/./urandom", "org.springframework.boot.loader.JarLauncher"]
```

### Versão Java 25

```
FROM eclipse-temurin:25-jre-jammy AS builder

WORKDIR /application
COPY target/kbe-rest-brewery-0.0.1-SNAPSHOT.jar app.jar
RUN java -Djarmode=layertools -jar app.jar extract

FROM eclipse-temurin:25-jre-jammy

WORKDIR /application
COPY --from=builder /application/dependencies/ ./
COPY --from=builder /application/spring-boot-loader/ ./
COPY --from=builder /application/snapshot-dependencies/ ./
COPY --from=builder /application/application/ ./

ENTRYPOINT ["java","org.springframework.boot.loader.launch.JarLauncher"]
```

Observação:  

O `org.springframework.boot.loader.JarLauncher`, foi atualizado para `org.springframework.boot.loader.launch.JarLauncher`

## 532. KBE - Introduction - Building Docker Images with Maven

_Introdução ao Build com Maven_

Problema: nome do `.jar` muda a cada versão.

Solução: usar propriedades do Maven:

```
${project.build.finalName}
```

Versionamento de imagens:

```xml
<tag>latest</tag>
<tag>${project.version}</tag>
```

Benefícios:

- Automação do versionamento
- Evita edição manual
- Integração com Docker Hub

## 533. KBE - Introducing Docker Maven

_Introduzindo Docker Maven Plugin_

O plugin **fabric8 docker-maven-plugin** permite:

- Build de imagens Docker
- Execução de containers
- Integração com Maven

Status:

- Fabric8 foi descontinuado
- Substituído por **Eclipse JKube**

### Configuração Básica

```xml
<plugin>
    <groupId>io.fabric8</groupId>
    <artifactId>docker-maven-plugin</artifactId>
    <version>0.35.0</version>
</plugin>
```

Funcionalidades:

- build
- push
- start/stop
- integração com testes

## 534. KBE - Using Properties in Builds

_Uso de Propriedades no Build_

Uso de propriedades Maven para:

- Nome do artefato
- Nome da imagem
- Versionamento

Exemplo:

```xml
<name>springframeworkguru/${project.build.finalName}</name>
```

Tags:

```xml
<tag>latest</tag>
<tag>${project.version}</tag>
```

Benefícios:

- Versionamento automático
- Integração com pipeline de release

## 535. KBE - Pushing to Docker Hub

_Publicando no Docker Hub_

Para publicar imagens:

1. Criar conta no Docker Hub
2. Configurar credenciais no Maven (`settings.xml`)

### Comando

```bash
mvn clean package docker:build docker:push
```

### Processo

- Build do projeto
- Build da imagem Docker
- Push para Docker Hub

Resultado:

- Imagem disponível publicamente
- Tags `latest` e `snapshot` publicadas



