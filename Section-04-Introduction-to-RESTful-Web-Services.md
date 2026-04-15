# Documento Técnico — [Introdução a RESTful Web Services e HTTP]

## Visão Geral da Seção

Esta seção marca a transição de **Dependency Injection com Spring** para o desenvolvimento de **RESTful Web Services**.

### Objetivos principais:

* Compreender o conceito de **REST**
* Entender o papel do **HTTP** como base de comunicação
* Aprender boas práticas da indústria para APIs REST
* Preparar o ambiente conceitual antes da implementação com **Spring MVC**
* Introduzir ferramentas como **Project Lombok**

### Conclusões-chave:

* **Dependency Injection** é essencial e se torna natural com prática
* REST não é um padrão formal, mas sim um **conjunto de boas práticas amplamente adotadas**
* Muitas implementações REST estão incorretas — entender os fundamentos é crítico
* HTTP é a base de tudo: entender seu funcionamento é obrigatório

# HTTP Protocol (Hypertext Transfer Protocol)

## Histórico e Evolução

* Criado por Tim Berners-Lee em 1989 (CERN)
* Inicialmente um protocolo simples compatível com **telnet**
* Evoluiu junto com o crescimento da web e dos navegadores

### Conceito central:

* **HTTP = mecanismo de transporte**
* **HTML / JSON = conteúdo transportado**

## Estrutura HTTP (Request/Response)

```bash
GET /resource HTTP/1.1

HTTP/1.1 200 OK
Content-Type: application/json

{ ... }
```

* **Request**: enviado pelo cliente
* **Response**: retornado pelo servidor
* Componentes:
  * Headers
  * Body (opcional)

## Evolução das Versões HTTP

| Versão   | Destaques                                    |
| -------- | -------------------------------------------- |
| HTTP/0.9 | Simples, baseado em texto                    |
| HTTP/1.0 | Crescimento da web                           |
| HTTP/1.1 | Persistência (keep-alive), headers avançados |
| HTTP/2   | Performance (multiplexing, menor latência)   |
| HTTP/3   | Uso de QUIC (substitui TCP), mais eficiência |

### Conclusões:

* Para desenvolvedores REST, **HTTP/1.1, 2 e 3 são praticamente equivalentes**
* Diferenças são **infraestrutura e performance**, não semântica

## Pilha de Protocolos

```mermaid
graph TD
    A[HTTP/1.1] --> B[TCP]
    C[HTTP/2] --> B
    D[HTTP/3] --> E[QUIC]
    B --> F[IP]
    E --> F
```

# HTTP Request Methods (Verbs)

## Principais Métodos

| Método  | Descrição            |
| ------- | -------------------- |
| GET     | Recuperar recurso    |
| POST    | Criar recurso        |
| PUT     | Criar ou atualizar   |
| PATCH   | Atualização parcial  |
| DELETE  | Remover recurso      |
| HEAD    | Metadados (sem body) |
| OPTIONS | Métodos suportados   |
| TRACE   | Debug                |
| CONNECT | Tunnel TCP           |

## Diferença crítica: POST vs PUT

* **POST** → criação (não idempotente)
* **PUT** → criação ou atualização (idempotente)

## Safe Methods

* Não alteram estado do servidor:
  * `GET`, `HEAD`, `OPTIONS`, `TRACE`

## Idempotência

* Repetir a operação não muda o resultado

| Método | Idempotente |
| ------ | ----------- |
| GET    | ✔           |
| PUT    | ✔           |
| DELETE | ✔           |
| POST   | ✘           |

## Tabela Resumo

| METHOD | Request Body | Response Body | Safe | Idempotent | Cacheable |
| ------ | ------------ | ------------- | ---- | ---------- | --------- |
| GET    | No           | Yes           | Yes  | Yes        | Yes       |
| POST   | Yes          | Yes           | No   | No         | Yes       |
| PUT    | Yes          | Yes           | No   | Yes        | No        |
| DELETE | No           | Yes           | No   | Yes        | No        |

## HTTP Status Codes

### Categorias:

* **1xx** → Informacional
* **2xx** → Sucesso
* **3xx** → Redirecionamento
* **4xx** → Erro do cliente
* **5xx** → Erro do servidor

### Mais comuns:

* `200 OK`
* `201 Created`
* `204 No Content`
* `400 Bad Request`
* `401 Unauthorized`
* `404 Not Found`
* `500 Internal Server Error`

# REST (Representational State Transfer)

## Definição

* Criado por Roy Fielding
* Estilo arquitetural baseado em:
  * HTTP
  * Recursos (resources)
  * Representações (JSON/XML)

## Conceitos Fundamentais

* **Resource** → entidade (ex: `/users/1`)
* **Representation** → JSON ou XML
* **Stateless** → servidor não mantém estado do cliente
* **HTTP verbs + status codes** → comunicação

## CRUD com HTTP

```mermaid
graph LR
    A[CREATE] --> POST
    B[READ] --> GET
    C[UPDATE] --> PUT/PATCH
    D[DELETE] --> DELETE
```

## Terminologia REST

* **URI** → identificador único
* **URL** → URI com localização
* **Message** → payload (JSON/XML)
* **Verb** → ação HTTP

## HATEOAS (Avançado)

* API fornece links para navegação dinâmica
* Permite **auto-descoberta de recursos**

## Conclusões:

* REST é **flexível e amplamente adotado**
* Não existe padrão rígido → depende de boas práticas
* JSON é o formato dominante

# Richardson Maturity Model (RMM)

Criado por Leonard Richardson

## Níveis de Maturidade

| Nível | Descrição              |
| ----- | ---------------------- |
| 0     | RPC/POX (anti-pattern) |
| 1     | Recursos (URIs)        |
| 2     | Uso de HTTP verbs      |
| 3     | Hypermedia (HATEOAS)   |

## Evolução

```mermaid
graph TD
    A[Level 0: POX] --> B[Level 1: Resources]
    B --> C[Level 2: HTTP Verbs]
    C --> D[Level 3: Hypermedia]
```

## Conclusões:

* **Nível 2 é o padrão da indústria atual**
* Nível 3 é mais avançado e menos adotado
* Nível 0 deve ser evitado

# Spring Framework e REST

## Ecossistema Spring

### Server-side (criação de APIs)

* **Spring MVC**
  * Baseado em Servlet API (blocking)
  * Padrão tradicional (MVC)
* **Spring WebFlux**
  * Não-bloqueante (reactive)
  * Baseado em Project Reactor
* **WebFlux.fn**
  * Estilo funcional
  * Alternativa a annotations

### Client-side (consumo de APIs)

* **RestTemplate**
  * Maduro, em manutenção
* **WebClient**
  * Moderno, reativo, recomendado

## Marshalling / Unmarshalling

* **Marshalling** → Java → JSON/XML
* **Unmarshalling** → JSON/XML → Java
* Padrão no Spring Boot:
  * **Jackson**

## SPA + REST

* Frontend desacoplado via HTTP/JSON
* Frameworks comuns:
  * React, Angular, Vue

### Conclusão:

* Backend e frontend são **independentes**
* REST atua como camada de abstração

# Demonstração com Postman (Resumo)

## Fluxo de Requisição

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Client->>Server: HTTP GET /api/v1/beer
    Server-->>Client: JSON + Headers + Status 200
```

### Elementos importantes:

* Headers (Content-Type, Accept, etc.)
* Body (JSON)
* Status Code

# Conclusão Geral da Seção

* REST é o padrão dominante para APIs modernas
* HTTP é a base fundamental
* Entender:
  * **Verbs**
  * **Status Codes**
  * **Idempotência**
  * **Stateless**
* É essencial antes de implementar com Spring

### Próximos passos:

* Uso de **Project Lombok**
* Implementação prática com **Spring MVC**

## Perguntas e Respostas para Treinar para Entrevistas

- [Perguntas e Respostas](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/Section-04-Questions-and-Answers)
