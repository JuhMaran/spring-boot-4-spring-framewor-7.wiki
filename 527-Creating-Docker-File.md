_KBE - Criando o Dockerfile_

Neste vídeo, será criado um Dockerfile básico para o projeto.

Uma nova branch chamada `docker-base` é criada para facilitar a comparação de alterações.

O Dockerfile será criado dentro da estrutura do projeto Maven (`src/main`).

### Dockerfile Básico

```
FROM openjdk:11-jre-slim
ENV JAVA_OPTS " -Xms512m -Xmx512m -Djava.security.egd=file:/dev/./urandom"
WORKDIR application
COPY ../../../target/kbe-rest-brewery-0.0.1-SNAPSHOT.jar ./
ENTRYPOINT ["java", "-jar", "kbe-rest-brewery-0.0.1-SNAPSHOT.jar"]
```

### Explicação

- `FROM`: imagem base com JRE leve
- `ENV`: configurações de memória e otimização de startup da JVM
- `WORKDIR`: diretório de execução
- `COPY`: copia o JAR gerado pelo Maven
- `ENTRYPOINT`: comando de inicialização da aplicação