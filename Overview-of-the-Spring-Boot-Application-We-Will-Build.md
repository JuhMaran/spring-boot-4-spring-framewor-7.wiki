## Visão Geral da Aplicação Spring Boot

Nesta seção, construiremos uma aplicação web simples com **Spring Boot**, acessada por meio de um navegador e comunicando-se via **HTTP**. Por padrão, a aplicação será executada na porta **8080**, utilizando o **Tomcat embarcado** do Spring Boot (tradicionalmente, aplicações web usam a porta 80, mas 8080 é comum no ecossistema Java).

Quando iniciarmos a aplicação, ela rodará dentro da **JVM**, com o Tomcat embarcado recebendo as requisições e encaminhando-as para os **controllers Spring MVC**.

## Fluxo da Requisição

1. O navegador envia uma requisição HTTP.
2. O **Tomcat** a recebe na porta 8080.
3. O **Controller Spring MVC** processa a requisição.
4. A chamada é delegada à **camada de serviço**.
5. Para acesso a dados, utilizamos **Spring Data JPA**.
6. O **Hibernate** (implementação JPA) gera o SQL via **JDBC**.
7. Os dados são persistidos ou recuperados do banco **H2 em memória**.
8. O retorno passa pelo serviço e controller.
9. O **Thymeleaf** gera o HTML enviado ao navegador.

Grande parte da implementação — especialmente dos repositórios — é gerada automaticamente pelo Spring Data JPA, sem necessidade de escrever SQL manual.

## Estrutura do Projeto

Seguiremos um padrão comum de organização em pacotes:

* **controllers** – Controllers Spring MVC
* **services** – Interfaces e implementações de serviços (boa prática para injeção de dependências)
* **repositories** – Interfaces de repositório (implementação gerada automaticamente)
* **domain** – Entidades JPA (POJOs com getters e setters)

Normalmente, serviços são definidos por interfaces, pois podem ter múltiplas implementações. Já controllers geralmente não exigem esse padrão.

> Ao final desta seção, teremos uma aplicação web funcional, capaz de persistir e recuperar dados de um banco em memória, seguindo uma arquitetura limpa e bem organizada.
