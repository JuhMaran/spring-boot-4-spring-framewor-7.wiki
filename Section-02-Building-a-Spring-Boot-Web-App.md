Nesta seção, o curso sai da teoria e entra na prática. O objetivo principal é fazer você **construir uma aplicação web funcional com Spring Boot**, mesmo que ainda sem aprofundamento completo nos conceitos.

## 1. Visão geral da seção

Aqui você aprende:

* Criar um projeto com Spring Boot
* Entender a estrutura do projeto
* Construir uma aplicação web simples (MVC)
* Persistir dados com JPA
* Criar relacionamento entre entidades
* Entender o fluxo completo de uma aplicação

👉 A ideia é: aprender fazendo.

## 2. Tecnologias utilizadas

### Stack principal da seção

* Spring Boot 4.x
* Spring Framework 7
* Java 25 (LTS)
* Apache Maven 3.9+
* Spring Web (Spring MVC)
* Spring Data JPA
* Hibernate (implementação JPA)
* H2 Database (in-memory)
* Embedded Tomcat
* Thymeleaf (template engine – introduzido conceitualmente)

## 3. O que é Spring Boot (conceito fundamental)

### Spring Framework vs Spring Boot

* **Spring Framework**
  * Conjunto de bibliotecas
  * Ex: DI, Web, Transactions
* **Spring Boot**
  * Camada de automação
  * Resolve configuração manual
  * Fornece:
    * Auto-configuration
    * Starter dependencies

### Fluxo de inicialização do Spring Boot

```mermaid
flowchart TD
    A[Main Class @SpringBootApplication] --> B["SpringApplication.run()"]
    B --> C[Auto Configuration]
    C --> D[Start Embedded Tomcat]
    D --> E[Application Ready]
```

## 4. Arquitetura da aplicação construída

A aplicação segue o padrão em camadas:

```mermaid
flowchart LR
    Browser -->|HTTP Request| Tomcat
    Tomcat --> SpringBoot
    SpringBoot --> Controller
    Controller --> Service
    Service --> Repository
    Repository --> Database["(H2)"]
    Database --> Repository
    Repository --> Service
    Service --> Controller
    Controller --> Thymeleaf
    Thymeleaf -->|HTML| Browser
```

### Explicação das camadas

* **Controller**
  * Recebe requisições HTTP
* **Service**
  * Contém lógica de negócio
* **Repository**
  * Acesso a dados (Spring Data JPA)
* **Domain**
  * Entidades (POJOs)

## 5. Estrutura do projeto (Maven Standard)

```text
project/
 ├── pom.xml
 ├── src/
 │   ├── main/
 │   │   ├── java/
 │   │   └── resources/
 │   │       ├── application.properties
 │   │       ├── static/
 │   │       └── templates/
 │   └── test/
 │       ├── java/
 │       └── resources/
 └── target/
```

### Arquivos importantes

* `pom.xml` → dependências e build
* `application.properties` → configuração
* `@SpringBootApplication` → ponto de entrada

## 6. Criação do projeto (Spring Initializr)

A aplicação é gerada via **Spring Initializr** com dependências:

* Spring Web
* Spring Data JPA
* H2 Database

## 7. Comandos via CLI

### Verificação do ambiente

```bash
java -version
javac -version
mvn -v
```

### Build do projeto

```bash
mvn clean install
```

ou usando Maven Wrapper:

```bash
./mvnw clean install
```

### Executar aplicação

```bash
mvn spring-boot:run
```

ou:

```bash
./mvnw spring-boot:run
```

### Acessar aplicação

```text
http://localhost:8080
```

## 8. Persistência com JPA

### Entidade básica

```java
@Entity
public class Author {

    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long id;

    private String firstName;
    private String lastName;
}
```

### Conceitos importantes

* `@Entity` → classe mapeada para tabela
* `@Id` → chave primária
* `@GeneratedValue` → geração automática
* POJO → objeto simples Java

## 9. Relacionamentos com JPA

### Many-to-Many (Autor ↔ Livro)

```mermaid
erDiagram
    AUTHOR ||--o{ AUTHOR_BOOK : has
    BOOK ||--o{ AUTHOR_BOOK : has
```

### Implementação

#### Author

```java
@ManyToMany(mappedBy = "authors")
private Set<Book> books;
```

#### Book

```java
@ManyToMany
@JoinTable(
    name = "author_book",
    joinColumns = @JoinColumn(name = "book_id"),
    inverseJoinColumns = @JoinColumn(name = "author_id")
)
private Set<Author> authors;
```

### Conceitos chave

* `@ManyToMany` → relacionamento bidirecional
* `@JoinTable` → tabela intermediária
* `Set` → evita duplicidade

## 10. Spring Data JPA (abstração poderosa)

Você **não escreve SQL manualmente**.

```mermaid
flowchart TD
    A[Repository Interface] --> B[Spring Data JPA]
    B --> C[Hibernate]
    C --> D[JDBC]
    D --> E[Database]
```

### Benefícios

* Menos código
* Menos erros
* Alta produtividade

## 11. Embedded Server (Tomcat)

* Não precisa instalar servidor externo
* Já vem embutido no Spring Boot
* Porta padrão: **8080**

## 12. Principais conceitos da seção

### Conceitos essenciais

* Spring Boot simplifica configuração
* Aplicações seguem arquitetura em camadas
* JPA abstrai persistência
* Hibernate gera SQL automaticamente
* Starter dependencies evitam configuração manual
* Auto-configuration reduz boilerplate
* Embedded Tomcat elimina necessidade de servidor externo

### Conceitos arquiteturais

* MVC (Model-View-Controller)
* Separação de responsabilidades
* Repository Pattern
* ORM (Object Relational Mapping)

## 13. Fluxo completo da aplicação

```mermaid
sequenceDiagram
    participant Browser
    participant Controller
    participant Service
    participant Repository
    participant DB

    Browser->>Controller: HTTP Request
    Controller->>Service: Processa lógica
    Service->>Repository: Busca dados
    Repository->>DB: Query
    DB-->>Repository: Dados
    Repository-->>Service: Resultado
    Service-->>Controller: Dados
    Controller-->>Browser: HTML Response
```

## 14. Conclusão da Seção 2

Ao final desta seção, você já é capaz de:

* Criar um projeto Spring Boot do zero
* Entender a estrutura padrão de um projeto
* Construir uma aplicação web simples
* Persistir dados com JPA
* Criar relacionamentos entre entidades
* Entender o fluxo completo de uma aplicação








