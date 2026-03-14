## 13. Visão Geral da Aplicação Spring Boot que Construiremos

Nesta aula vamos fazer uma visão geral da aplicação web que construiremos.

Desenvolveremos uma **aplicação web simples**, acessada por meio de um **navegador**.

O fluxo será o seguinte:

1. O navegador enviará requisições HTTP.
2. A aplicação Spring Boot estará **escutando na porta 8080**.

Tradicionalmente:

* porta **80** → padrão HTTP
* porta **8080** → padrão histórico para **servidores Java**

O Spring Boot utiliza um **servidor Tomcat embutido**, que por padrão escuta na **porta 8080**.

---

### Fluxo da Requisição

1. O navegador envia a requisição.
2. O **Tomcat** recebe a requisição.
3. O Tomcat encaminha para a aplicação **Spring Boot**.
4. O **Spring MVC Controller** processa a requisição.

Como o cliente é um navegador, a resposta será:

* **HTML**
* usando **HTTP**

---

### Ambiente de Execução

Quando a aplicação inicia:

1. Ela roda no **sistema operacional host**.
2. Dentro da **JVM (Java Virtual Machine)**.
3. O **Tomcat embutido** é iniciado.
4. Dentro do Tomcat, a aplicação **Spring Boot** é executada.

---

### Arquitetura da Aplicação

Fluxo típico da requisição:

```
Browser
   ↓
Tomcat
   ↓
Spring MVC Controller
   ↓
Service Layer
   ↓
Spring Data JPA Repository
   ↓
Hibernate
   ↓
JDBC
   ↓
H2 Database (in-memory)
```

Importante:

* **Não escreveremos SQL manualmente**
* O SQL será gerado automaticamente pelo **Hibernate**

---

### Fluxo de Resposta

1. Dados são recuperados do banco
2. Retornam pelo **repository**
3. Passam pela **service layer**
4. O **controller** envia os dados para o **template engine**
5. O **Thymeleaf** gera o **HTML**
6. O navegador renderiza a página

---

### Estrutura de Pacotes

Seguiremos um padrão comum em aplicações Spring.

```
controllers
services
repositories
domain
```

---

#### controllers

Contém os **Spring MVC Controllers**.

---

#### services

Contém os **serviços da aplicação**.

Normalmente:

* definimos uma **interface**
* criamos uma **implementação**

Isso facilita **Dependency Injection**.

---

#### repositories

Contém **interfaces de repositório**.

O **Spring Data JPA gera automaticamente a implementação**.

---

#### domain

Contém **POJOs (Plain Old Java Objects)**.

Essas classes:

* possuem propriedades
* getters
* setters

Elas serão configuradas como **JPA Entities**.

---

### Resultado Final

Ao final desta seção teremos:

* uma aplicação web funcional
* persistindo dados
* usando **H2 database em memória**
