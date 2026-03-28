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
    DB[(Database)] --> Repository
    Repository --> Service
    Service --> Controller
    Controller --> Thymeleaf
    Thymeleaf --> Browser
```









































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
