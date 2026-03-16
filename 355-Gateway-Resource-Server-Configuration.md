## Aula 355 — Configuração do Gateway como Resource Server

Até este momento do projeto, o **Spring Cloud Gateway** está configurado apenas para **rotear requisições** para os serviços backend. Isso significa que o Gateway aceita qualquer requisição recebida e a encaminha para os serviços internos sem realizar **qualquer verificação de segurança**.

No entanto, em arquiteturas modernas baseadas em **microservices**, é bastante comum utilizar o Gateway como **primeira camada de segurança**, configurando **Spring Security** diretamente nele para realizar autenticação utilizando **OAuth2**.

Neste projeto, a autenticação é baseada em **JWT (JSON Web Token)**. Quando utilizamos JWT em arquiteturas distribuídas, existem duas estratégias comuns para aplicar segurança.

## Estratégias de Segurança em Arquiteturas com API Gateway

A primeira estratégia consiste em **centralizar toda a autenticação no Gateway**. Nesse modelo:

* todo o tráfego que entra no Gateway é autenticado
* uma vez autenticado, o tráfego é encaminhado para os serviços internos sem novas validações

Essa abordagem reduz o custo de processamento nos serviços internos, pois a autenticação ocorre apenas uma vez.

A segunda estratégia — que está se tornando cada vez mais comum na indústria — consiste em **validar o token JWT tanto no Gateway quanto nos serviços backend**.

Nesse modelo:

* o Gateway valida o token antes de encaminhar a requisição
* cada **Resource Server** também valida o token e aplica regras adicionais de autorização

Essa abordagem cria uma arquitetura de segurança **em camadas**.

No projeto apresentado nesta aula, os três serviços REST já possuem autenticação configurada. Portanto, não haverá alteração nesses serviços. O objetivo é adicionar **uma verificação adicional de segurança no Gateway**.

Dessa forma:

* o Gateway bloqueia tráfego malicioso ou não autenticado
* os serviços backend continuam aplicando **autorização baseada em roles**

## Arquitetura de Segurança Resultante

Com essa configuração, o fluxo de autenticação passa a funcionar da seguinte forma:

```mermaid
flowchart LR
    Client[Client / API Consumer]

    Gateway[Spring Cloud Gateway<br>OAuth2 Resource Server]

    Service1[REST API v1<br>Spring MVC]
    Service2[REST API v2<br>Spring WebFlux]
    Service3[REST API v3<br>Spring WebFlux + MongoDB]

    AuthServer[OAuth2 Authorization Server<br>Port 9000]

    Client --> AuthServer
    AuthServer --> Client

    Client --> Gateway

    Gateway --> Service1
    Gateway --> Service2
    Gateway --> Service3
```

Nesse fluxo:

1. O cliente solicita um **access token** ao **Authorization Server**.
2. O cliente envia requisições para o **Gateway** incluindo o token JWT.
3. O Gateway valida o token antes de encaminhar a requisição.
4. Se o token for válido, a requisição é encaminhada para o serviço correspondente.

## Adicionando Suporte ao OAuth2 Resource Server

Para que o Gateway consiga validar tokens JWT, é necessário adicionar a dependência responsável pelo **OAuth2 Resource Server**.

Essa dependência habilita os componentes do **Spring Security** responsáveis por:

* processar tokens **Bearer**
* validar **JWT**
* criar o contexto de autenticação da requisição

Após adicionar a dependência, o próximo passo é configurar o **issuer do token** no arquivo `application.yaml`.

## Configuração do JWT no application.yaml

Para que o Gateway consiga validar o token corretamente, ele precisa saber **qual servidor emitiu o token**. Essa informação é fornecida através da propriedade:

`spring.security.oauth2.resourceserver.jwt.issuer-uri`

No projeto, o **Authorization Server** está executando na porta **9000**.

Quando essa propriedade é configurada, o Spring Security automaticamente:

* localiza o endpoint `.well-known/openid-configuration`
* recupera as chaves públicas do Authorization Server
* configura internamente o **JWT decoder**

Caso essa configuração esteja incorreta ou ausente, o Spring Security poderá gerar erros durante o startup relacionados à ausência de um **JWT processor**.

## Configuração de Segurança com Spring WebFlux

O **Spring Cloud Gateway** utiliza a stack reativa baseada em **Spring WebFlux**. Por esse motivo, a configuração de segurança deve utilizar as APIs reativas do **Spring Security**.

Para isso, é necessário criar uma classe de configuração que:

1. habilite **WebFlux Security** utilizando `@EnableWebFluxSecurity`
2. registre um bean do tipo `SecurityWebFilterChain`

O `SecurityWebFilterChain` é o equivalente reativo do `SecurityFilterChain` utilizado em aplicações baseadas em **Spring MVC**.

Ele define como as requisições HTTP serão interceptadas e processadas pelo **Spring Security**.

## Regras de Segurança Aplicadas

A configuração de segurança definida nesta aula estabelece três regras principais.

### 1. Todas as requisições devem ser autenticadas

A regra `anyExchange().authenticated()` indica que **todas as requisições que passam pelo Gateway devem possuir autenticação válida**.

Isso significa que qualquer endpoint exposto pelo Gateway exigirá um **JWT válido**.

### 2. Autenticação baseada em JWT

A configuração `oauth2ResourceServer().jwt()` habilita o suporte a **JWT tokens**.

Com essa configuração, o Spring Security:

* verifica o cabeçalho `Authorization`
* extrai o **Bearer Token**
* valida o token utilizando as chaves públicas do Authorization Server

### 3. Desativação de CSRF

A proteção **CSRF** é desabilitada.

Isso ocorre porque APIs REST normalmente são **stateless** e utilizam **Bearer Tokens** para autenticação. Nesse cenário, a proteção CSRF não é necessária.

## Fluxo de Autenticação no Gateway

Após a configuração, o fluxo de autenticação funciona da seguinte forma:

```mermaid
sequenceDiagram
    participant Client
    participant AuthServer
    participant Gateway
    participant Service

    Client->>AuthServer: Solicita Access Token
    AuthServer-->>Client: JWT Token

    Client->>Gateway: Requisição com Authorization Bearer Token
    Gateway->>Gateway: Validação do JWT

    alt Token válido
        Gateway->>Service: Encaminha requisição
        Service-->>Gateway: Resposta
        Gateway-->>Client: HTTP 200
    else Token inválido
        Gateway-->>Client: HTTP 401 Unauthorized
    end
```

Se o token não estiver presente ou for inválido, o Gateway retorna a resposta:

`HTTP 401 Unauthorized`

Sem encaminhar a requisição para os serviços internos.

## Testando a Configuração

Após iniciar o Gateway na porta **8080**, é possível testar o comportamento utilizando o **Postman**.

Se uma requisição for enviada sem token JWT, o retorno esperado é:

`HTTP 401 Unauthorized`

Isso confirma que o Gateway está corretamente protegido.

Após obter um **access token** no Authorization Server, o token pode ser incluído no cabeçalho da requisição:

`Authorization: Bearer <token>`

Com o token válido, as requisições passam a ser encaminhadas normalmente para as rotas:

* `/api/v1/...`
* `/api/v2/...`
* `/api/v3/...`

## Atualização de Sintaxe no Spring Security

Durante o desenvolvimento do projeto, ocorreu uma atualização do **Spring Boot**, que também atualizou a versão do **Spring Security**.

Com essa atualização, alguns métodos utilizados anteriormente passaram a ser marcados como **deprecated**.

As mudanças envolvem apenas **ajustes de sintaxe** na configuração de segurança.

A nova abordagem utiliza APIs mais modernas do Spring Security, garantindo que o código esteja alinhado com as práticas recomendadas para versões futuras do framework.

Essa atualização também torna o projeto **compatível com futuras versões do Spring Framework**, pois alguns métodos antigos provavelmente serão removidos em versões posteriores, possivelmente no **Spring Framework 7**.

## Observação sobre a Dependência do Gateway

No projeto atualizado, a dependência do Gateway foi ajustada para utilizar o **Reactive Gateway**, através do artefato:

`spring-cloud-starter-gateway-server-webflux`

Essa dependência é compatível com a stack reativa baseada em **Spring WebFlux**, garantindo que o Gateway opere utilizando o modelo **non-blocking** suportado pelo **Project Reactor**.
