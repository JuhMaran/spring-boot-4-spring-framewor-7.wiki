O processo de build do Gradle é composto por **três fases principais**:

1. **Initialization**
2. **Configuration**
3. **Execution**

Durante a fase de execução, o Gradle executa uma série de **tasks**.

Diferentemente do Maven, que utiliza:

* **Phases**
* **Goals**

o Gradle utiliza **Tasks**.

Apesar da terminologia diferente, o conceito geral é semelhante.

---

## Tasks Executadas no Build

Quando executamos um build, o Gradle executa diversas tasks automaticamente, por exemplo:

* `compileJava`
* `processResources`
* `classes`
* `resolveMainClassName`
* `bootJar`
* `jar`
* `assemble`
* `compileTestJava`
* `test`
* `check`
* `build`

Essas tasks são registradas automaticamente pelos **plugins**.

---

## Diretório de Build

Diferentemente do Maven, que utiliza o diretório:

```
target/
```

o Gradle utiliza:

```
build/
```

Estrutura típica:

```
build/
 ├─ classes
 ├─ libs
 ├─ reports
 └─ resources
```

---

## Artefatos Gerados

Os artefatos finais ficam em:

```
build/libs
```

Exemplo:

```
spring-7-gateway-gradle-0.0.1-SNAPSHOT.jar
```

Esse é o **JAR executável do Spring Boot**, contendo todas as dependências necessárias para executar a aplicação.
