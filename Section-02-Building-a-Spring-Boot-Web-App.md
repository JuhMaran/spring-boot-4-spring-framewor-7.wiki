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










