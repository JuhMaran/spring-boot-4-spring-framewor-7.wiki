_Seção 2: Construindo uma Aplicação Web com Spring Boot_

## 11. Introdução à Construção de uma Aplicação Web com Spring Boot

Agora que resolvemos a configuração básica inicial, espero que você já tenha o ambiente de desenvolvimento configurado, pois nesta seção do curso vamos mergulhar diretamente no Spring Boot.

Vamos construir uma aplicação web muito fundamental usando Spring Boot. Trabalharemos com controllers MVC básicos. Você aprenderá mais sobre isso ao longo desta seção, utilizando templates para renderizar HTML na aplicação web.

Vamos cobrir bastante conteúdo e avançar em um ritmo relativamente rápido. A ideia aqui é colocar você em prática com o Spring Boot, permitindo que você construa uma aplicação e perceba o quão rapidamente é possível montá-la.

Após isso, aprofundaremos em conceitos como dependency injection no Spring Framework, que é um conceito extremamente poderoso. Em seguida, veremos como construir APIs RESTful. Por fim, exploraremos o Project Lombok, que reduz significativamente o código boilerplate.

Mas primeiro, vamos iniciar construindo um projeto Spring Boot e uma pequena aplicação web para nos familiarizarmos com o framework.

## 12. Introdução ao Spring Boot

Neste conteúdo, vamos apresentar o Spring Framework.

O Spring é o framework Java mais popular para construção de aplicações enterprise. Por “enterprise”, entende-se aplicações altamente escaláveis e confiáveis, como grandes sistemas corporativos e websites de grande porte.

Mais de 60% das empresas que utilizam Java usam Spring — provavelmente esse número é ainda maior.

O Spring evoluiu bastante ao longo do tempo e é amplamente utilizado tanto em aplicações monolíticas quanto em arquiteturas modernas baseadas em microservices.

Ele é comumente utilizado como tecnologia de backend. Em aplicações web modernas, diversas chamadas são feitas do navegador para serviços backend — e frequentemente esses serviços são implementados com Spring.

O Spring Framework foi criado em 2003 por Rod Johnson como uma alternativa mais simples ao J2EE. Ele escreveu o livro “Expert One-on-One J2EE without EJB”, criticando a complexidade do EJB (Enterprise Java Beans), conhecido como “XML Hell”.

O foco do Spring sempre foi o uso de POJOs (Plain Old Java Objects) para simplificar o desenvolvimento.

### Linha do tempo resumida

* 2004 — Spring Framework 1.0
* 2007 — Spring 2.5 (introdução de annotations)
* 2009 — Spring 3.0 (configuração via Java)
* 2014 — Spring Boot 1.0
* 2017 — Spring 5 (programação reativa)
* 2022 — Spring 6 + Spring Boot 3 (Java 17+)

### Spring Framework vs Spring Boot

* **Spring Framework**

  * Conjunto de bibliotecas
  * Inclui Dependency Injection, Web, Transaction Management

* **Spring Boot**

  * Ferramenta de automação sobre o Spring Framework
  * Atua como um “wrapper”
  * Não pode existir sem o Spring Framework

### Recursos do Spring Boot

* Starter dependencies (dependências pré-configuradas)
* Auto-configuration baseada no classpath
* Configuração externa via arquivos ou variáveis de ambiente
* Logging automático
* Métricas de performance
* Health checks
* Mensagens de erro aprimoradas

### Projetos do ecossistema Spring

* Spring Data — persistência de dados
* Spring Cloud — sistemas distribuídos
* Spring Security — autenticação e autorização
* Spring Session — sessões distribuídas
* Spring Integration — integração empresarial
* Spring Batch — processamento batch
* Spring State Machine — máquina de estados

## 13. Visão Geral da Aplicação Web

Nesta seção, construiremos uma aplicação web simples.

O fluxo será:

* O navegador se comunica via HTTP
* A aplicação Spring Boot roda na porta 8080
* Um servidor Tomcat embutido recebe as requisições
* O Spring Boot processa e retorna HTML

Internamente:

* A aplicação roda dentro da JVM
* O Tomcat embutido recebe as requisições
* O Spring MVC Controller processa
* A lógica é delegada para a camada de serviço
* Persistência via Spring Data JPA
* Hibernate gera SQL automaticamente
* Banco utilizado: H2 (em memória)

### Fluxo da aplicação

* Request → Controller
* Controller → Service
* Service → Repository
* Repository → Database
* Resposta retorna ao Controller
* Controller envia dados para o template engine
* Template gera HTML
* HTML retorna ao navegador

## 14. Anatomia de um Projeto Spring Boot

O Spring Boot segue o padrão do Maven.

### Estrutura

* `pom.xml` — configuração do build
* `/target` — artefatos gerados
* `/src/main/java` — código fonte
* `/src/main/resources` — arquivos de configuração
* `/src/test` — testes

### Arquivos específicos do Spring Boot

* `application.properties` ou `application.yaml`
* `/static` — arquivos estáticos
* `/templates` — templates HTML
* `/db/migration` — scripts de banco

### Classe principal

```java
@SpringBootApplication
public class DemoApplication {
  public static void main(String[] args) {
    SpringApplication.run(DemoApplication.class, args);
  }
}
```

* Define ponto de entrada da aplicação
* Inicia o contexto Spring
* Executa auto-configuração

## 15. Criando Projeto com Spring Initializer

O Spring Initializer permite gerar um projeto pré-configurado.

Configurações usadas:

* Maven
* Java
* Spring Boot 4.x
* Dependências:

  * Spring Web
  * Spring Data JPA
  * H2 Database

## 16. Abrindo Projeto no IntelliJ

* Importar projeto Maven
* IDE reconhece automaticamente o `pom.xml`
* Dependências são baixadas automaticamente

## 17. Entidades JPA

Criamos classes POJO:

* Author
* Book

### Exemplo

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

## 18. Relacionamentos JPA

### Many-to-Many

* Um Author pode ter vários Books
* Um Book pode ter vários Authors

Uso de:

* `@ManyToMany`
* `@JoinTable`

## 20. `equals` e `hashCode`

Hibernate utiliza esses métodos para comparar entidades.

Estratégia usada:

* Baseada apenas no `id`

## 21. Spring Data Repositories

Exemplo:

```java
public interface BookRepository extends CrudRepository<Book, Long> {
}
```

* Implementação automática
* CRUD pronto para uso

## 22. Inicialização de Dados

Uso de:

```java
@Component
public class BootstrapData implements CommandLineRunner
```

* Executado ao iniciar a aplicação
* Popula banco automaticamente

## 24. Console H2

Configuração:

```properties
spring.h2.console.enabled=true
```

Acesso:

```
http://localhost:8080/h2-console
```

## 25. Introdução ao Spring MVC

MVC = Model + View + Controller

### Definições

* Model → dados (POJO)
* View → representação (HTML, JSON)
* Controller → processamento da requisição

## 26. Service Layer

Separação de responsabilidades:

* Controller → recebe requisição
* Service → lógica de negócio
* Repository → acesso a dados

## 27. Controller

Exemplo:

```java
@Controller
public class BookController {

    @RequestMapping("/books")
    public String getBooks(Model model) {
        model.addAttribute("books", bookService.findAll());
        return "books";
    }
}
```

## 28. Thymeleaf

Template engine para gerar HTML dinâmico.

Exemplo:

```html
<tr th:each="book : ${books}">
    <td th:text="${book.id}"></td>
    <td th:text="${book.title}"></td>
</tr>
```

## 29. Revisão Final

O que foi construído:

* Aplicação web funcional
* Persistência com JPA/Hibernate
* Banco H2 em memória
* MVC completo
* Renderização HTML com Thymeleaf

Sem necessidade de:

* Escrever SQL manual
* Configurar servidor externo

Essa seção demonstra como o Spring Boot permite criar rapidamente aplicações web completas com alta produtividade e baixo acoplamento.

---

## Tecnologias Utilizadas

* **Spring Framework:** Framework base para desenvolvimento de aplicações Java enterprise (DI, MVC, transações)
* **Spring Boot:** Camada de automação sobre o Spring, responsável por auto-configuration e simplificação do setup
* **Spring Data JPA:** Abstração para persistência de dados baseada em JPA
* **Hibernate:** Implementação da JPA responsável pelo ORM e geração de SQL
* **Apache Tomcat:** Servidor web embutido utilizado para executar a aplicação
* **H2 Database:** Banco de dados em memória utilizado para desenvolvimento e testes
* **Thymeleaf:** Template engine para renderização de páginas HTML dinâmicas
* **Apache Maven:** Ferramenta de build e gerenciamento de dependências
* **Spring Initializer:** Ferramenta para geração de projetos Spring Boot pré-configurados
* **Java 25 (LTS):** Linguagem base da aplicação

## Principais Conceitos Abordados

### 1. Arquitetura em Camadas (Layered Architecture)

* Separação em:
  * Controller (entrada HTTP)
  * Service (regras de negócio)
  * Repository (acesso a dados)
* Promove baixo acoplamento e alta coesão

### 2. Padrão MVC (Model-View-Controller)

* **Model** → dados da aplicação (entidades)
* **View** → renderização (Thymeleaf / HTML)
* **Controller** → manipulação das requisições

### 3. Auto-Configuration

* Configuração automática baseada no classpath
* Reduz necessidade de configuração manual

### 4. Starter Dependencies

* Conjuntos de dependências pré-configuradas
* Exemplo: `spring-boot-starter-web`

### 5. Dependency Injection (DI)

* Inversão de controle gerenciada pelo Spring
* Objetos são injetados automaticamente

### 6. POJOs (Plain Old Java Objects)

* Classes simples Java
* Independentes de frameworks

### 7. Persistência com JPA

* Mapeamento objeto-relacional (ORM)
* Uso de annotations como:
  * `@Entity`
  * `@Id`
  * `@GeneratedValue`

### 8. Relacionamentos entre Entidades

* **Many-to-Many** → Author ↔ Book
* **One-to-Many** → Publisher → Book

### 9. Spring Data Repositories

* Interfaces como `CrudRepository`
* CRUD automático sem implementação manual

### 10. Hibernate (ORM)

* Converte objetos Java em SQL
* Gerencia contexto de persistência

### 11. Banco de Dados em Memória

* Uso do H2
* Dados voláteis (reset ao reiniciar)

### 12. Inicialização de Dados

* Uso de `CommandLineRunner`
* Execução automática ao subir a aplicação

### 13. Fluxo de Requisição Web

```mermaid
flowchart LR
    A[Client] --> B[Controller]
    B --> C[Service]
    C --> D[Repository]
    D --> E[(Database)]
    E --> D
    D --> C
    C --> B
    B --> F[View - Thymeleaf]
    F --> A
```

### 14. Template Engine (Thymeleaf)

* Geração de HTML dinâmico
* Integração com Spring MVC
* Uso de atributos como:
  * `th:each`
  * `th:text`

### 15. Embedded Server

* Aplicação roda com servidor embutido (Tomcat)
* Não requer deploy externo

### 16. Convenção sobre Configuração

* Forte uso de padrões padrão (defaults)
* Reduz necessidade de configuração manual

### 17. Build e Execução com Maven

* Build automatizado via `pom.xml`
* Execução via CLI (`mvn spring-boot:run`)

### 18. Redução de Boilerplate

* Uso de abstrações e automação
* Menos código repetitivo

Esses tópicos representam a base essencial para compreender como uma aplicação web com Spring Boot é estruturada, executada e escalada.

