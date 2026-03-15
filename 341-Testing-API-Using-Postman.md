## 341. Testando a API utilizando Postman

Nesta aula iremos **testar a configuração de segurança da aplicação** utilizando o **Postman**. O objetivo é verificar se o **OAuth2 Resource Server** configurado anteriormente está funcionando corretamente.

Antes de iniciar os testes, é necessário garantir que o **Spring Authorization Server** esteja em execução. No exemplo apresentado no curso, ele está configurado para rodar na porta:

`http://localhost:9000`

Portanto, o projeto responsável pelo servidor de autenticação deve ser iniciado em **uma janela separada da IDE**, pois ele será responsável por **emitir os tokens de acesso utilizados pelo Resource Server**.

## Inicializando a aplicação WebFlux

Com o **Authorization Server** em execução, o próximo passo é iniciar a aplicação **Spring Reactive**.

Após alguns instantes, o projeto será compilado e iniciado. No console será possível observar que:

* o servidor **Netty** iniciou na porta `8080`
* os dados iniciais foram carregados na **base de dados em memória (H2)**

Isso indica que a aplicação está pronta para receber requisições HTTP.

## Testando acesso sem autenticação

O primeiro teste consiste em realizar uma requisição no **Postman** sem fornecer nenhum mecanismo de autenticação.

Nesse cenário, ao realizar uma requisição para o endpoint:

`GET /api/v2/beer`

o servidor responde com:

`401 Unauthorized`

Esse comportamento é **exatamente o esperado**, pois na configuração de segurança definimos que:

`anyExchange().authenticated()`

Ou seja, **todas as requisições devem estar autenticadas**.

Se nenhuma credencial for fornecida, o Spring Security bloqueará o acesso automaticamente.

## Obtendo um Access Token com OAuth 2.0

Agora precisamos obter um **Access Token** a partir do **Spring Authorization Server**.

No Postman, isso é feito configurando o tipo de autorização como:

**OAuth 2.0**

Em seguida configuramos os seguintes parâmetros:

* **Grant Type:** `Client Credentials`
* **Access Token URL:** `http://localhost:9000/oauth2/token`
* **Client ID:** `oidc-client`
* **Client Secret:** `secret`
* **Scope:** `message.read message.write`

Essas credenciais foram previamente configuradas no **Spring Authorization Server**.

Embora o exemplo utilize um **client secret simples**, ele serve apenas para fins didáticos. Em ambientes reais, **credenciais e segredos devem ser protegidos adequadamente**.

## Gerando o token no Postman

Após configurar os parâmetros, utilizamos a opção:

**Get New Access Token**

O Postman então realiza uma requisição ao endpoint:

`/oauth2/token`

do Authorization Server.

Se as credenciais estiverem corretas, o servidor retornará um **Access Token JWT**.

Esse token pode ser salvo no Postman com um nome, por exemplo:

`reactive1`

Depois disso, selecionamos a opção:

**Use Token**

Assim, o Postman passa a incluir automaticamente o token nas requisições subsequentes.

## Como o token é enviado na requisição

Quando o token é utilizado, o Postman adiciona automaticamente o seguinte cabeçalho HTTP:

```
Authorization: Bearer <JWT_TOKEN>
```

Esse cabeçalho é conhecido como **Bearer Token Authentication**.

O valor após `Bearer` é um **JWT (JSON Web Token)** que contém:

* informações do cliente autenticado
* escopos autorizados
* tempo de expiração
* assinatura digital

## Requisição autenticada

Agora, ao enviar novamente a requisição:

`GET /api/v2/beer`

o token JWT é incluído no cabeçalho da requisição.

O fluxo ocorre da seguinte forma:

1. A requisição chega ao **Resource Server**
2. O **Spring Security** intercepta a requisição
3. O token JWT é extraído do cabeçalho `Authorization`
4. A assinatura do token é validada
5. O `issuer` do token é verificado
6. Caso o token seja válido, a requisição é autorizada

Como resultado, o servidor retorna:

`200 OK`

com a lista de registros armazenados no banco de dados.

## Exemplo de resposta da API

A resposta retornada pela API contém uma lista de objetos representando cervejas cadastradas no sistema.

Cada objeto possui campos como:

* `id`
* `beerName`
* `beerStyle`
* `upc`
* `quantityOnHand`
* `price`
* `createdDate`
* `lastModifiedDate`

Esses dados foram previamente carregados na base **H2 em memória** durante a inicialização da aplicação.

## Fluxo completo de autenticação

O fluxo de autenticação que ocorre nesta arquitetura pode ser resumido da seguinte forma:

1. O **cliente (Postman)** solicita um token ao **Authorization Server**
2. O **Authorization Server** autentica o cliente
3. Um **JWT Access Token** é emitido
4. O cliente envia esse token para o **Resource Server**
5. O **Resource Server** valida o token
6. Se o token for válido, o acesso ao endpoint é permitido

Esse é o fluxo padrão de autenticação **OAuth 2.0 utilizando Resource Server com JWT**.

## Observação importante

Para que os testes funcionem corretamente, o projeto:

`spring-7-auth-server`

deve estar **em execução**, pois ele é responsável por **emitir os tokens JWT utilizados pelo Resource Server**.

Sem o Authorization Server ativo, **não será possível obter um Access Token válido**.

## Nota sobre versões da stack

Na implementação do curso, o exemplo utiliza:

* **Spring Boot 3.4**
* **Spring Security 6**
* configuração em `application.properties`

Na implementação atual utilizada no ambiente de referência:

* **Spring Boot 4**
* **Spring Framework 7**
* configuração em `application.yaml`

Apesar dessas diferenças, **o fluxo de autenticação OAuth2 e o funcionamento do Resource Server permanecem conceitualmente idênticos**.


