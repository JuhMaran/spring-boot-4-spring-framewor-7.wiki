# Resumo - Building a Spring Boot Web App

## 1. Objetivo da Seção

Esta seção tem como foco:
* Introduzir o uso prático do **Spring Boot**
* Construir uma **aplicação web simples**
* Apresentar conceitos fundamentais que serão aprofundados posteriormente.

### Conceitos-Chave

* Desenvolvimento **hands-on**
* Uso de **Spring MVC**
* Rendrização de **template engine (Thymeleaf)**
* Preparação para:
   * Dependency Injection (DI)
   * APIs REST
   * Lombok

## 2. Spring Framework - Fundamentos

### Definição

O **Spring Framework** é um framework Java para desenvolvimento e apliações **enterprise-grade**, ou seja:

* Escaláveis
* Confiáveis
* Utilizadas em ambientes corporativows

### Principais Características

* Amplamente adotado (bancos, varejo, fintechs)
* Base para aplicações modernas:
   * Monólitos
   * Microservices

## 3. Evolução do Spring

### Linha do Tempo Simplificada

```mermaid
timeline
    2003 : Criação por Rod Johnson
    2004 : Lançamento oficial
    2007 : Spring 2.5 (Annotations)
    2009 : Spring 3.0 (Java Config)
    2014 : Spring Boot 1.0
    2022 : Spring 6 + Boot 3
```

### Motivação Original

Problemas do J2EE:
* Complexidade excessiva
* Uso intenso de XML ("XML Hell")

Solução proposta pelo Spring:
* Uso de **POJOs**
* Redução de configuração
* Simplicidade

## 4. Spring Framework vs Spring Boot

| Aspecto      | Spring Framework         | Spring Boot              |
| ------------ | ------------------------ | ------------------------ |
| Natureza     | Framework base           | Camada de automação      |
| Função       | Fornece bibliotecas      | Simplifica uso do Spring |
| Configuração | Manual (ou mais verbosa) | Auto-configuração        |
| Dependência  | Independente             | Depende do Spring        |

### Insight importante (pegadinha comum)

* É possível usar **Spring sem Spring Boot**
* NÃO é possível usar **Spring Boot sem Spring Framework**

## 5. Arquitetura do Spring Framework

### Principais Módulos

* **Core Container**
   * Beans
   * Application Context
   * SpEL
* **Data Access**
   * JDBC 
   * ORM
   * Transações
* **Web**
   * MVC
   * WebFlux
* **Outros**
   * AOP
   * Messaging
   * Tests

## 6. Recursos do Spring Boot

### 6.1 Starter Dependencies

* Dependencias pré-configuradas
* Evitam configuração manual extensa

Exemplo:
* `spring-boot-starter-web`

### 6.2 Auto Configuration

* Configuração automática baseada no classpath

Exemplo:
* H2 no classpath → banco em memória configurado automaticamente

### 6.3 Externalized Configuration

Configuração via:
* `application.properties`
* `application.yaml`
* Variáveis de Ambiente

### 6.4 Outros recursos

* Logging automático
* Métricas
* Health checks
* Mensagens de erro detalhadas

## 7. Ecossitema Spring

Principais projetos:

| Projeto            | Função                            |
| ------------------ | --------------------------------- |
| Spring Data        | Persistência (Repository Pattern) |
| Spring Security    | Autenticação e autorização        |
| Spring Cloud       | Microservices e cloud             |
| Spring Batch       | Processamento em lote             |
| Spring Session     | Sessões distribuídas              |
| Spring Integration | Integração entre sistemas         |

## 8. Arquitetura da Aplicação Web

### Fluxo da Requisição

```mermaid
flowchart TD
    Browser --> Tomcat
    Tomcat --> Controller
    Controller --> Service
    Service --> Repository
    Repository --> Hibernate
    Hibernate --> JDBC
    JDBC --> H2[(H2 Database)]
```

### Fluxo de Resposta

```mermaid
flowchart TD
    DB[(Database)] --> Repository
    Repository --> Service
    Service --> Controller
    Controller --> Thymeleaf
    Thymeleaf --> Browser
```

### Pontos Importantes

* Porta padrão: **8080**
* Servidor embutido: **Tomcat**
* HTML gerado via **Thymeleaf**
* SQL gerado automaticamente pelo **Hibernate**

### Pegadinhas

* Desenvolvedor **não escreve SQL diretamente**.
* O fluxo envolve múltiplas camadas (não é direto controller -> DB)

## 9. Estrutura de Camadas (Layered Architecture)

| Camada     | Responsabilidade        |
| ---------- | ----------------------- |
| Controller | Recebe requisições HTTP |
| Service    | Regras de negócio       |
| Repository | Acesso a dados          |
| Domain     | Entidades               |

### Boa Prática

* Service como **interface + implementação**.
* Facilita:
   * Testes
   * Dependency Injection

## 10. Estrutura de Projeto (Maven)

### Estrutura padrão

```text
src
 ├─ main
 │   ├─ java
 │   └─ resources
 └─ test
     ├─ java
     └─ resources
```

### Diretórios Importantes

* `main/java`: código fonte
* `main/resources`: configurações e templates
* `test`: testes

### Diretórios Especiais do Spring Boot

* `static`: CSS, JS, imagens
* `templates`: HTML (Thymeleaf)
* `db/migration`: scripts de banco

### Arquivos Importantes

* `pom.xml`: dependências e build
* `application.properties` ou `application.yaml`: configuração
* `@SpringBootApplication`: ponto de entrada

### Pegadinha Comum

* Component Scan:
   * Funciona apenas no pacote principal e subpacotes
   * Classes fora disso **não são detectdas**

## 11. Criação do Projeto - Spring Initializer

### Ferramenta

* [start.spring.io](https://start.spring.io/)

### Configuração Usada

* Maven
* Java 25
* Spring Boot 4+
* Jar

### Dependências

* Spring Web
* Spring Data JPA
* H2 Database

### Conceito Importante

**Starter = conjunto de dependências prontas**.

Antes do Spring Boot:  
* Configuração manual Complexa

Depois:  
* Apenas adicionar starter

## 12. JPA - Entidades

### Definição

JPA é a especificação para persistência de dados em Java.

### Exemplo de Entidades

* `Author`
* `Book`

### Anotações Principais

| Annotation        | Função                   |
| ----------------- | ------------------------ |
| `@Entity`         | Define entidade          |
| `@Id`             | Chave primária           |
| `@GeneratedValue` | Geração automática do ID |

### Requisitos

* POJOs
* Getters e Setters

## 13. Relacionamentos JPA

### Tipo Utilizado

```java
@ManyToMany
```

### Justificativa

* Um autor -> vários livros
* Um livro -> vários autores

### Estrutura do Relacionamento

```mermaid
erDiagram
    AUTHOR ||--o{ AUTHOR_BOOK : relates
    BOOK ||--o{ AUTHOR_BOOK : relates
```

### Join Table

* Nome: `author_book`
* Colunas:
   * `author_id`
   * `book_id`

### Pegadinhas

* Uso de `Set` ao invés de `List`
   * Evita duplicação
* Lado dono do relacionamento importa (`mappedBy`)

## 14. Equals e HashCode em Entidades

### Importância

* Usado internamente pelo Hibernate
* Impacta comportamento em coleções

### Estratégia Adotada

* Comparação pelo **ID**

```text
Mesmo ID -> entidades iguais
```

### Boas Práticas

* Implementar:
   * `equals()`
   * `hashCode()`
   * `toString()`

### Pegadinha

* Comparar todas as propriedades pode gerar inconsistências

## 15. Spring Data Repositories

### Definição

Interfaces para acesso a dados com implementação automática.

### Exemplo

```java
CrudRepository<Author, Long>
```

### Métodos disponíveis

* `save()`
* `findById()`
* `findAll()`
* `delete()`
* `count()`

### Conceitos Importantes

* Uso de **Generics**
* Implementação gerada em runtime
* Registrados como **Spring Beans**

### Pegadinha

* Não implementar manualmente o repositório.
* O Spring Data faz isso automaticamente.

## 16. Fluxo Geral da Aplicação

```mermaid
flowchart TD
    A[Browser] --> B[Tomcat]
    B --> C[Spring Boot]
    C --> D[Controller]
    D --> E[Service]
    E --> F[Repository]
    F --> G[Hibernate]
    G --> H[Database]
```

## 17. Resumo Final

### O que você deve saber para entrevistas

* Diferença entre **Spring vs Spring Boot**
* Conceito de **Auto Configuration**
* Arquitetura em **camadas**
* Funcionamento do **Spring MVC**
* Papel do **Hibernate e JPA**
* Uso de **Repositories**
* Estrutura padrão de projetos **Maven**

### Pontos críticos (alto valor)

* Spring Boot = **produtividade**
* Hibernate = **abstração de SQL**
* JPA = **padrão de persistência**
* Starter Dependencies = **simplificação**
* Auto-configuração = **menos código**

### Erros comuns

* Confundir Spring com Spring Boot
* Escrever SQL manual sem necessidade
* Ignorar `equals()` e `hashCode()`
* Colocar classes fora do component scan
* Tentar implementar repositórios manualmente

<br><br><br><br><br>

11. [Introduction to Building a Spring Boot Web App](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/11-Introduction-to-Building-a-Spring-Boot-Web-App)
12. [Introduction to Spring Boot](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/12-Introduction-to-Spring-Boot)
13. [Overview of the Spring Boot Application we will Build](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/13-Overview-of-the-Spring-Boot-Application-we-will-Build)
14. [Anatomy of a Spring Boot Project](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/14-Anatomy-of-a-Spring-Boot-Project)
15. [Use Spring Initilizer to Create a New Project](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/15-Use-Spring-Initilizer-to-Create-a-New-Project)
16. [Open Spring Boot Project in IntelliJ](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/16-Open-Spring-Boot-Project-in-IntelliJ)
17. [Using JPA Entities for Database Persistence](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/17-Using-JPA-Entities-for-Database-Persistence)
18. [JPA Relationships - Relationships Between Tables](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/18-JPA-Relationships-Relationships-Between-Tables)
19. [Course Code Examples in GitHub](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/19-Course-Code-Examples-in-GitHub)
20. [How to Determine Equality in Hibernate](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/20-How-to-Determine-Equality-in-Hibernate)
21. [Using Spring Data Repositories](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/21-Using-Spring-Data-Repositories)
22. [Initializing Data with Spring Boot](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/22-Initializing-Data-with-Spring-Boot)
23. [Configuring Publisher Relationships](url)
24. [Introduction to H2 Database Console](url)
25. [Introduction to Spring MVC](url)
26. [Create Service Layer](url)
27. [How to Configure Spring MVC Controllers](url)
28. [Using Thymeleaf Templates to Generate Dynamic HTML](url)
29. [Review of the Completed Spring Boot Project](url)
