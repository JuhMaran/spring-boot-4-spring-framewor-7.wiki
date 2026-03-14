## 14. Anatomia de um Projeto Spring Boot

Projetos Spring Boot seguem o **layout padrão do Maven**, estabelecido em **2005 com Maven 2.0**.

Esse layout acabou se tornando **padrão da indústria para projetos Java**.

Também é utilizado por ferramentas como **Gradle**.

---

### Estrutura do Projeto

Na raiz do projeto encontramos:

```text
pom.xml
README.md
src
target
```

---

### pom.xml

Arquivo principal do Maven.

Contém:

* metadados do projeto
* dependências
* plugins de build

---

### README.md

Arquivo Markdown com informações do projeto.

Quando o projeto está no **GitHub**, ele aparece na página principal do repositório.

---

### target

Diretório onde o Maven coloca os **artefatos gerados no build**.

---

### src

Contém o código fonte.

Estrutura:

```text
src
 ├─ main
 │   ├─ java
 │   └─ resources
 └─ test
     ├─ java
     └─ resources
```

---

### main/java

Código fonte da aplicação.

---

### main/resources

Arquivos não Java:

* arquivos de configuração
* imagens
* templates

---

### test/java

Testes unitários.

---

### test/resources

Recursos usados durante testes.

---

### Arquivos Específicos do Spring Boot

Dentro de: 

```text
src/main/resources
```

Teremos:

```text
application.properties
ou
application.yml
```

Eles definem **configurações da aplicação**.

---

### Diretórios Especiais

```text
static
templates
db/migration
```

---

#### static

Arquivos estáticos:

* imagens
* JavaScript
* CSS

Servidos automaticamente pelo Spring Boot.

---

#### templates

Arquivos de **templates HTML** usados pelo **Thymeleaf**.

---

#### db/migration

Scripts de **migração de banco de dados**.

---

### Classe Principal da Aplicação

A classe principal possui a annotation:

```java
@SpringBootApplication
```

Ela define o **ponto de entrada da aplicação**.

O método `main()` inicia a aplicação:

```java
SpringApplication.run(...)
```

---

### Component Scan

O Spring Boot realiza **component scanning**:

* no **pacote principal**
* e em **todos os subpacotes**

Se componentes estiverem fora dessa hierarquia, **não serão detectados automaticamente**.

---

### Teste Padrão

Projetos criados com **Spring Initializer** incluem um teste simples:

```java
@SpringBootTest
```

Esse teste apenas verifica se **a aplicação inicia sem erros**.

---

### Organização de Pacotes

Um padrão comum é organizar por **função**.

Exemplo:

```text
authserver
 ├─ bootstrap
 ├─ config
 ├─ controller
 ├─ domain
 ├─ mappers
 ├─ model
 ├─ repositories
 └─ services
```

Isso facilita a navegação no projeto.

---

### Maven Wrapper

Projetos gerados pelo Spring Initializer incluem o **Maven Wrapper**.

Ele permite executar Maven **sem precisar instalá-lo localmente**.

Arquivos:

```text
mvnw
mvnw.cmd
.mvn
```

Exemplo de comando:

```bash
./mvnw build
```
