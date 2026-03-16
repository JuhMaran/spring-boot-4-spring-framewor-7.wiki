## 353. v1 Route Mapping

Nesta aula começaremos a configurar o **Spring Cloud Gateway** para suportar **rotas (routes)** que irão encaminhar requisições para os serviços da aplicação.

Grande parte da configuração do **Spring Cloud Gateway** é realizada dentro dos arquivos de configuração da aplicação, especialmente utilizando **YAML**. Por esse motivo, nesta implementação utilizaremos o arquivo `application.yaml` em vez de `application.properties`.

O formato **YAML** oferece maior flexibilidade para estruturas hierárquicas e listas de configuração, o que o torna especialmente adequado para a configuração de rotas no Gateway.

Caso você não esteja familiarizado com a sintaxe YAML, é importante observar que:

* A estrutura depende fortemente de **indentação correta**
* Listas são definidas utilizando **hífens (`-`)**
* Erros de indentação podem gerar comportamentos inesperados

## Estrutura Básica da Configuração do Gateway

A configuração do Gateway é feita dentro da propriedade:

```
spring.cloud.gateway
```

Dentro dessa configuração definimos as **rotas**, que representam regras de roteamento utilizadas para direcionar requisições recebidas pelo Gateway.

Cada rota possui alguns elementos principais:

* `id`
* `uri`
* `predicates`

Esses elementos definem **como e para onde uma requisição será encaminhada**.

Podemos representar conceitualmente essa estrutura da seguinte forma:

```mermaid
flowchart TD
    Gateway[Spring Cloud Gateway]
    Gateway --> Route1[Route]
    Route1 --> Predicate[Predicate]
    Route1 --> URI[URI Destino]
```

### Definindo a Primeira Rota

Nesta aula foi criada a primeira rota para encaminhar requisições ao serviço **Spring REST MVC** desenvolvido anteriormente no curso.

Cada rota precisa possuir um identificador único definido pela propriedade:

```
id
```

O único requisito para essa propriedade é que ela seja **única dentro da configuração do Gateway**. O nome pode ser qualquer um — inclusive um nome arbitrário — mas uma prática comum é utilizar o **nome do serviço destino**, o que facilita a manutenção da configuração.

Neste caso, o identificador utilizado foi:

```
spring-7-rest-mvc
```

### Definindo o Destino da Rota (`uri`)

A propriedade `uri` define **para onde as requisições devem ser encaminhadas**.

No exemplo da aula, a rota foi configurada para enviar requisições para o serviço que está executando localmente na porta **8081**:

```
http://localhost:8081
```

Esse serviço corresponde à aplicação **Spring REST MVC** que foi criada anteriormente no curso.

### Predicates (Regras de Correspondência)

Para que o Gateway saiba **quando utilizar uma determinada rota**, utilizamos os chamados **predicates**.

Os **predicates** funcionam como **regras de correspondência** que determinam quando uma requisição deve ser encaminhada para um destino específico.

O Spring Cloud Gateway possui diversos tipos de predicates, como:

* Path
* HTTP Method
* Header
* Query Parameters
* Host
* Cookie
* entre outros

No entanto, o caso mais comum — utilizado na maioria das aplicações — é o **roteamento baseado em path**.

### Roteamento Baseado em Path

Nesta aula foi configurado um predicate utilizando:

```
Path=/api/v1/*
```

Isso significa que **qualquer requisição cujo caminho comece com `/api/v1/` será roteada para o serviço configurado na `uri`**.

O caractere `*` representa um **wildcard**, indicando que qualquer subcaminho após `/api/v1/` deve ser considerado.

Exemplos de URLs que correspondem a essa regra:

```
/api/v1/beer
/api/v1/customer
/api/v1/order/123
```

Podemos representar esse fluxo de roteamento da seguinte forma:

```mermaid
flowchart LR
    Client[Client Request] --> Gateway[Spring Cloud Gateway :8080]
    Gateway -->|Path /api/v1/*| RestMVC[Spring REST MVC :8081]
```

Nesse cenário:

1. O cliente envia uma requisição para o **Gateway na porta 8080**
2. O Gateway verifica o **path da requisição**
3. Se o path começar com `/api/v1/`, a requisição é **encaminhada para o serviço na porta 8081**

## Testando o Roteamento

Após configurar a rota, o **Spring Cloud Gateway** é iniciado na porta **8080**.

Para testar o comportamento do Gateway, foi realizada uma requisição utilizando **Postman** para o endpoint:

```
http://localhost:8080/api/v1/beer
```

Inicialmente, a requisição retornou:

```
401 Unauthorized
```

Isso ocorreu porque o serviço protegido exige **autenticação OAuth2**, e a requisição não continha um **token de acesso válido**.

Depois de gerar um novo **Access Token OAuth2**, a requisição foi enviada novamente incluindo o header:

```
Authorization: Bearer <access_token>
```

Após isso, a requisição retornou:

```
200 OK
```

com o payload JSON contendo os dados da API.

---

# Fluxo Completo da Requisição

O processo completo da requisição ocorre da seguinte forma:

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant REST_API

    Client->>Gateway: GET /api/v1/beer
    Gateway->>REST_API: Encaminha requisição (porta 8081)
    REST_API->>REST_API: Validação do token OAuth2
    REST_API-->>Gateway: Retorna resposta JSON
    Gateway-->>Client: Resposta HTTP
```

Nesse fluxo:

1. O cliente envia a requisição ao **Spring Cloud Gateway**
2. O Gateway identifica que o path corresponde à regra configurada
3. A requisição é encaminhada ao **serviço REST MVC**
4. O serviço processa a requisição
5. A resposta retorna através do Gateway até o cliente

Esse comportamento demonstra que o **Gateway está funcionando corretamente como intermediário entre cliente e serviços backend**.

## Interpretação da Configuração

A configuração realizada nesta aula pode ser interpretada da seguinte forma:

* Existe uma **rota chamada `spring-7-rest-mvc`**
* Essa rota envia requisições para **`http://localhost:8081`**
* Sempre que o path da requisição começar com **`/api/v1/`**

Portanto:

**todas as requisições destinadas a `/api/v1/*` serão encaminhadas para a aplicação Spring Boot executando na porta 8081.**

## Serviços Necessários em Execução

Para que o teste funcione corretamente, três aplicações precisam estar em execução:

* `spring-7-auth-server`
* `spring-7-rest-mvc`
* `spring-7-gateway`

Além disso, é necessário gerar um **novo token OAuth 2.0** utilizando **Postman** antes de realizar as chamadas autenticadas.

## Nota de Atualização de Implementação

Na implementação atualizada do ambiente:

* **Spring Boot 4.0.3**
* **Spring Framework 7**
* **Spring Cloud 2025.1.0**
* **Java SE 25**

O Spring Cloud Gateway utiliza a configuração baseada em:

```
spring.cloud.gateway.server.webmvc.routes
```

Isso ocorre porque nas versões mais recentes foi introduzido suporte ao **Gateway baseado em Spring MVC**, através da dependência:

```
spring-cloud-starter-gateway-server-webmvc
```

Nas versões utilizadas pelo instrutor, o Gateway utilizava predominantemente **WebFlux**, com a dependência:

```
spring-cloud-starter-gateway
```

Apesar dessa diferença de implementação interna, **o modelo de configuração de rotas permanece conceitualmente o mesmo**.