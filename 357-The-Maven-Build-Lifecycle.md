O **Maven Build Lifecycle** é composto por várias fases que representam as etapas de construção de um projeto.

Durante o curso, grande parte dessas operações foi executada automaticamente pela IDE (como IntelliJ), mas internamente o processo sempre esteve utilizando **Maven**.

As principais fases do ciclo de build são:

| Fase       | Função                                                   |
| ---------- | -------------------------------------------------------- |
| `validate` | Verifica se a estrutura do projeto está correta          |
| `compile`  | Compila o código Java                                    |
| `test`     | Executa os testes unitários                              |
| `package`  | Empacota o código compilado em um artefato (ex.: `.jar`) |
| `verify`   | Executa verificações adicionais e testes de integração   |
| `install`  | Instala o artefato no repositório Maven local            |
| `deploy`   | Publica o artefato em um repositório remoto              |

Essas fases são **cumulativas**.

Por exemplo:

* Executar `test` executa automaticamente:

```
validate → compile → test
```

* Executar `verify` executa:

```
validate → compile → test → package → verify
```

Caso alguma fase falhe, as fases seguintes **não serão executadas**.

---

## Diretório `target`

Durante o build, o Maven gera os artefatos no diretório:

```
target/
```

Esse diretório contém:

* classes compiladas
* arquivos gerados
* artefatos `.jar`
* relatórios de teste

Boa prática em projetos Git:

```
target/
```

deve ser ignorado no `.gitignore`.

---

## Compilação do projeto

Ao executar a fase:

```bash
compile
```

o Maven:

1. compila o código Java
2. gera os **Java bytecodes**
3. coloca os arquivos em:

```
target/classes
```

Ferramentas como:

* `Project Lombok`
* `MapStruct`

executam **annotation processing durante a fase `compile`**, gerando código automaticamente.

Esses arquivos gerados aparecem em:

```
target/generated-sources
```

---

## Empacotamento (`package`)

A fase `package` cria o artefato principal do projeto.

Normalmente são gerados dois arquivos:

```
spring-7-rest-mvc-0.0.1-SNAPSHOT.jar
spring-7-rest-mvc-0.0.1-SNAPSHOT.jar.original
```

Diferença entre eles:

| Arquivo         | Conteúdo                                 |
| --------------- | ---------------------------------------- |
| `.jar.original` | Apenas o código compilado                |
| `.jar`          | Jar executável com todas as dependências |

O segundo é conhecido como **fat jar**.

---

## Install

A fase `install` copia o artefato para o **repositório Maven local**:

```
~/.m2/repository
```

Isso permite que outros projetos Maven utilizem esse artefato como dependência.

---

## Deploy

A fase `deploy` publica o artefato em um **repositório Maven remoto**, como:

* Nexus
* Artifactory
* Maven Central

Normalmente essa etapa é executada por **servidores de CI/CD**.

---

## Fases mais utilizadas por desenvolvedores Spring

No desenvolvimento cotidiano, as fases mais utilizadas são:

```
clean
package
```

Essas duas fases garantem que:

1. o build anterior seja removido
2. o projeto seja recompilado e empacotado novamente.
