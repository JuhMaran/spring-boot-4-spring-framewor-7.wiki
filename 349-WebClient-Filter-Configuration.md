## 349. Configuração do Filtro do WebClient

Neste ponto do curso, já configuramos a **segurança da aplicação com Spring Security**, porém **ainda não configuramos o `WebClient` para utilizar OAuth2**.

Ou seja, a aplicação já possui:

* um **Authorization Server** responsável por emitir **JWT tokens**;
* um **Resource Server** protegido por **Spring Security**;

porém o **cliente HTTP (`WebClient`) ainda não está autenticando suas requisições** ao acessar o Resource Server.

Nesta aula iremos configurar o **`WebClient` para obter automaticamente um token OAuth2 e utilizá-lo nas requisições**.

## Configurando o `WebClient`

A configuração é relativamente simples.

No projeto existe uma classe responsável por configurar o `WebClient`, chamada `WebClientConfig`.

Nessa classe já existe um **construtor que recebe a propriedade `rootUrl`**, utilizada para criar o `WebClient.Builder`.

Exemplo conceitual:

* `rootUrl` define a **URL base das requisições HTTP**
* o `WebClient.Builder` é utilizado para construir o cliente HTTP reativo

Agora precisamos **adicionar mais uma dependência ao construtor**:

```java
ReactiveOAuth2AuthorizedClientManager
```

Essa classe foi criada na aula anterior e é responsável por **gerenciar clientes OAuth2 autorizados**.

Portanto, o construtor passa a receber:

* `rootUrl`
* `ReactiveOAuth2AuthorizedClientManager`

Assim, o `WebClient` poderá utilizar esse gerenciador para **obter tokens JWT automaticamente**.

# Implementação usando `WebClientCustomizer`

A classe `WebClientConfig` implementa a interface:

```java
WebClientCustomizer
```

Essa interface permite **customizar globalmente o `WebClient.Builder` gerenciado pelo Spring Boot**.

O método implementado é:

```java
customize(WebClient.Builder webClientBuilder)
```

É dentro desse método que iremos configurar **o filtro OAuth2 do WebClient**.

## Criando o filtro OAuth2

Para habilitar OAuth2 no `WebClient`, utilizamos a classe:

```java
ServerOAuth2AuthorizedClientExchangeFilterFunction
```

Essa classe cria um **filtro de requisição HTTP** responsável por:

1. obter um **token OAuth2**
2. inserir o **Authorization Header**
3. enviar a requisição com **Bearer Token**

O filtro recebe como parâmetro o:

```java
ReactiveOAuth2AuthorizedClientManager
```

Ou seja, ele utiliza o **gerenciador de clientes autorizados** para solicitar tokens ao **Authorization Server**.

## Definindo o `ClientRegistrationId`

Um passo extremamente importante nesta configuração é definir:

```java
oauth.setDefaultClientRegistrationId("springauth");
```

O valor `"springauth"` deve ser **exatamente o mesmo identificador definido nas propriedades OAuth2 da aplicação**.

Esse identificador corresponde ao **registro do cliente OAuth2** definido em:

```
spring.security.oauth2.client.registration.springauth
```

Esse registro contém informações como:

* `client-id`
* `client-secret`
* `scope`
* `authorization-grant-type`
* `provider`

Sem essa configuração, o `WebClient` **não saberá qual cliente OAuth2 utilizar para obter o token**.

Se essa etapa for esquecida, **as requisições falharão com erro de autenticação**.

## Adicionando o filtro ao `WebClient`

Após criar o filtro OAuth2, precisamos adicioná-lo ao `WebClient.Builder`.

Isso é feito com:

```java
webClientBuilder.filter(oauth)
```

Além disso, também definimos a **URL base**:

```java
webClientBuilder.baseUrl(rootUrl)
```

Assim, todas as requisições feitas com esse `WebClient` irão:

1. solicitar um **token JWT ao Authorization Server**
2. adicionar o **Bearer Token automaticamente**
3. chamar o **Resource Server autenticado**

## Testando a configuração

Para que os testes funcionem corretamente, é necessário que os seguintes componentes estejam em execução:

### Authorization Server

porta:

```
9000
```

Projeto:

```
spring-7-auth-server
```

### Resource Server

porta:

```
8080
```

Projeto:

```
spring-7-reactive-mongo
```

---

Se algum desses serviços não estiver em execução, **os testes irão falhar**, pois agora estamos executando **testes mais próximos de um cenário de integração**.

Nesse fluxo:

1. O `WebClient` solicita um **JWT** ao Authorization Server
2. O token é retornado
3. O `WebClient` envia a requisição autenticada
4. O Resource Server valida o token
5. O endpoint retorna a resposta

Se tudo estiver configurado corretamente, os testes passam novamente.

## Erro comum durante a configuração

Durante a implementação foi cometido um erro comum:

Foi criado o **filtro OAuth2**, porém **ele não foi adicionado ao `WebClient.Builder`**.

Ou seja:

* o filtro existia
* mas o `WebClient` **não estava utilizando o filtro**

Após adicionar:

```java
webClientBuilder.filter(oauth)
```

a configuração passou a funcionar corretamente.

Esse é um erro muito comum ao configurar filtros no `WebClient`.

## Recapitulando a configuração completa

Para configurar corretamente o `WebClient` com OAuth2 precisamos:

### 1. Definir propriedades OAuth2

Essas propriedades permitem que a aplicação saiba **como obter um token JWT**.

Elas incluem:

* `token-uri`
* `client-id`
* `client-secret`
* `scope`
* `authorization-grant-type`

Essas configurações apontam para o **Spring Authorization Server**.

---

### 2. Criar o `ReactiveOAuth2AuthorizedClientManager`

Esse componente é responsável por:

* gerenciar clientes OAuth2
* solicitar tokens
* reutilizar tokens quando possível

---

### 3. Configurar o `WebClient`

No `WebClient` devemos:

1. injetar o `ReactiveOAuth2AuthorizedClientManager`
2. criar o filtro `ServerOAuth2AuthorizedClientExchangeFilterFunction`
3. definir o `ClientRegistrationId`
4. adicionar o filtro ao `WebClient.Builder`

## Fluxo completo da autenticação

Após essa configuração, o fluxo da requisição passa a funcionar da seguinte forma:

```
WebClient
   │
   │ solicita token OAuth2
   ▼
Spring Authorization Server
   │
   │ retorna JWT
   ▼
WebClient envia requisição com Bearer Token
   │
   ▼
Spring Resource Server
   │
   │ valida JWT
   ▼
Endpoint protegido retorna resposta
```

Ou seja, agora o `WebClient` está **totalmente integrado com OAuth2 e JWT**.

## Observação sobre versões (Spring Boot 4 / Spring Framework 7)

Na stack moderna utilizada:

* **Spring Framework 7**
* **Spring Boot 4**
* **Java 25**
* **WebFlux 4**
* **Jackson 3**

não houve mudanças relevantes na API utilizada para:

* `ReactiveOAuth2AuthorizedClientManager`
* `ServerOAuth2AuthorizedClientExchangeFilterFunction`
* `WebClientCustomizer`

Portanto, **a mesma abordagem apresentada pelo instrutor continua válida nas versões mais recentes do framework**.
