Section 37 - Spring Cloud Gateway
Assignment 35: Atividade — Completar Configuração de Rotas v2 e v3

## Instruções da Atividade (Assignment instructions)

* Complete os **mapeamentos de rotas** para chamadas da API **v2** e **v3**
* Utilize os **nomes dos projetos** como valores de `id` das rotas
* Verifique se a propriedade `server.port` foi atualizada corretamente em cada projeto
* Execute **todos os três projetos simultaneamente**
* Teste as chamadas da API através do **Gateway** utilizando **Postman**

## Questions for this assignment

## [🇺🇸 English Version]

**Is Spring Cloud Gateway Blocking or Non-Blocking?**

* **Answer:** Non-Blocking. Spring Cloud Gateway is built on the reactive stack.
* **Instructor:** Non-Blocking. Spring Cloud Gateway is built on the reactive stack.

## [🇧🇷 Versão em Português]

**O Spring Cloud Gateway é Blocking ou Non-Blocking?**

* **Resposta:** Non-Blocking. O Spring Cloud Gateway é construído sobre a **stack reativa**.
* **Instrutor:** Non-Blocking. O Spring Cloud Gateway é construído sobre a **stack reativa**.

---

## Explicação Técnica

O **Spring Cloud Gateway** foi projetado para funcionar sobre a **arquitetura reativa do Spring**, baseada em **Spring WebFlux** e **Project Reactor**.

Diferentemente do modelo tradicional baseado em **Spring MVC**, que utiliza um modelo **blocking** (baseado em threads por requisição), o Gateway utiliza um modelo **non-blocking e assíncrono**.

Isso significa que:

* Uma thread **não fica bloqueada aguardando resposta**
* O processamento utiliza **event loop e programação reativa**
* A aplicação consegue lidar com **um grande número de requisições simultâneas com menor consumo de recursos**

Esse modelo é especialmente importante para um **API Gateway**, pois ele frequentemente precisa lidar com alto volume de tráfego, encaminhando requisições para múltiplos serviços backend.

## Arquitetura de Roteamento Utilizada na Atividade

Nesta atividade o **Spring Cloud Gateway** atua como **ponto único de entrada da API**, encaminhando requisições para diferentes serviços com base na **versão da API**.

A arquitetura pode ser representada da seguinte forma:

```mermaid
flowchart LR
    Client[Client / Postman]

    Gateway[Spring Cloud Gateway :8080]

    Service1[Spring MVC API :8081<br>/api/v1]
    Service2[Reactive API :8082<br>/api/v2]
    Service3[Reactive Mongo API :8083<br>/api/v3]

    Client --> Gateway
    Gateway -->|Path /api/v1/*| Service1
    Gateway -->|Path /api/v2/*| Service2
    Gateway -->|Path /api/v3/*| Service3
```

Nesse cenário:

* **`spring-7-rest-mvc`** atende chamadas da **API v1**
* **`spring-7-reactive`** atende chamadas da **API v2**
* **`spring-7-reactive-mongo`** atende chamadas da **API v3**

Cada serviço executa em **uma porta diferente**, enquanto o Gateway centraliza o acesso.

---

# Fluxo de Processamento da Requisição

Quando uma requisição é enviada para o Gateway, ocorre o seguinte fluxo:

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Service

    Client->>Gateway: HTTP Request (/api/v2/beer)
    Gateway->>Gateway: Avalia predicates de rota
    Gateway->>Service: Encaminha requisição
    Service-->>Gateway: Retorna resposta
    Gateway-->>Client: HTTP Response
```

1. O cliente envia uma requisição HTTP para o **Gateway**
2. O Gateway analisa os **predicates configurados**
3. A rota correspondente é selecionada
4. A requisição é encaminhada ao **serviço backend**
5. A resposta retorna ao cliente através do Gateway

## Importância do Modelo Non-Blocking

O modelo **non-blocking** do Spring Cloud Gateway oferece diversas vantagens arquiteturais:

* Melhor **escalabilidade**
* Maior **eficiência no uso de threads**
* Melhor desempenho em **sistemas distribuídos**
* Ideal para **arquiteturas baseadas em microserviços**

Essas características tornam o Spring Cloud Gateway uma solução altamente adequada para ambientes modernos baseados em **APIs reativas e microserviços**.
