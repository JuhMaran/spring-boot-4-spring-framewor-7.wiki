## Visão Geral

O **Spring Security OAuth2 Client** fornece suporte para aplicações que atuam como **clientes OAuth 2.0 ou OpenID Connect (OIDC)**. Essas aplicações delegam autenticação ou autorização para um **Authorization Server** externo.

No **Spring Boot 4** com **Spring Security 7**, a configuração do cliente OAuth2 é realizada por meio de propriedades definidas em:

```yaml
spring.security.oauth2.client
```

Essa configuração permite registrar **clientes OAuth2**, definir **provedores de autenticação** e integrar a aplicação com **Authorization Servers compatíveis com OAuth 2.0 ou OIDC**.

Dependência necessária:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-security-oauth2-client</artifactId>
</dependency>
```

## Exemplo de Configuração (`application.yaml`)

```yaml
spring:
  application:
    name: spring-7-resttemplate

  security:
    oauth2:

      # Aplicação que protege APIs e valida JWT
      resourceserver:
        jwt:
          issuer-uri: http://localhost:9000

      # Aplicação que atua como cliente OAuth2
      client:

        registration:
          spring-oauth:
            provider: spring-oauth
            client-id: oidc-client
            client-secret: secret
            authorization-grant-type: client_credentials
            scope:
              - message.read
              - message.write

        provider:
          spring-oauth:
            authorization-uri: http://localhost:9000/oauth2/authorize
            token-uri: http://localhost:9000/oauth2/token
```

## Estrutura da Configuração

A configuração do OAuth2 Client é organizada da seguinte forma:

```
spring.security.oauth2.client
 ├── registration
 │     └── <client-id>
 │
 └── provider
       └── <provider-id>
```

| Seção          | Função                                              |
| -------------- | --------------------------------------------------- |
| `registration` | Define os clientes OAuth2 utilizados pela aplicação |
| `provider`     | Define os endpoints do Authorization Server         |

## Propriedades de `registration`

Cada entrada na seção `registration` representa um **cliente OAuth2 registrado no Authorization Server**.

Exemplo:

```yaml
spring.security.oauth2.client.registration.spring-oauth
```

### Propriedades disponíveis

| Propriedade                    | Descrição                                                   |
| ------------------------------ | ----------------------------------------------------------- |
| `provider`                     | Identificador do provedor OAuth2 utilizado pelo cliente     |
| `client-id`                    | Identificador do cliente registrado no Authorization Server |
| `client-secret`                | Segredo associado ao cliente                                |
| `client-authentication-method` | Método de autenticação usado no endpoint de token           |
| `authorization-grant-type`     | Tipo de fluxo OAuth2 utilizado                              |
| `redirect-uri`                 | URI para redirecionamento após autenticação                 |
| `scope`                        | Lista de escopos solicitados pelo cliente                   |
| `client-name`                  | Nome amigável do cliente                                    |

## Tipos de Grant (`authorization-grant-type`)

| Grant Type           | Descrição                                       |
| -------------------- | ----------------------------------------------- |
| `authorization_code` | Fluxo padrão para autenticação de usuários      |
| `client_credentials` | Comunicação entre serviços (machine-to-machine) |
| `refresh_token`      | Renovação de access tokens                      |
| `password`           | Fluxo legado (não recomendado)                  |

## Propriedades de `provider`

A seção `provider` define os **endpoints do Authorization Server**.

Exemplo:

```yaml
spring.security.oauth2.client.provider.spring-oauth
```

### Propriedades disponíveis

| Propriedade                       | Descrição                                                        |
| --------------------------------- | ---------------------------------------------------------------- |
| `authorization-uri`               | Endpoint de autorização do Authorization Server                  |
| `token-uri`                       | Endpoint responsável por emitir tokens                           |
| `user-info-uri`                   | Endpoint que retorna informações do usuário autenticado          |
| `user-info-authentication-method` | Método de autenticação para acessar o endpoint `user-info-uri`   |
| `user-name-attribute`             | Atributo utilizado para identificar o usuário                    |
| `jwk-set-uri`                     | Endpoint que fornece as chaves públicas para validação de tokens |
| `issuer-uri`                      | Endpoint de descoberta OpenID Connect ou metadata OAuth2         |

## Uso de `issuer-uri`

Quando `issuer-uri` é definido, o Spring Security utiliza o mecanismo **OpenID Connect Discovery** para descobrir automaticamente os endpoints do Authorization Server.

Endpoint utilizado:

```
{issuer-uri}/.well-known/openid-configuration
```

Exemplo:

```yaml
spring:
  security:
    oauth2:
      client:
        provider:
          spring-oauth:
            issuer-uri: http://localhost:9000
```

## Integração com OAuth2 Resource Server

Uma aplicação Spring também pode atuar como **Resource Server**, validando tokens JWT emitidos pelo Authorization Server.

Configuração:

```yaml
spring.security.oauth2.resourceserver
```

Exemplo:

```yaml
spring:
  security:
    oauth2:

      resourceserver:
        jwt:
          issuer-uri: http://localhost:9000

      client:
        registration:
          spring-oauth:
            provider: spring-oauth
            client-id: oidc-client
            client-secret: secret
```

## Fluxo OAuth2 — Authorization Code

```mermaid
sequenceDiagram
    participant User
    participant Client as Spring Boot Client
    participant AuthServer as Authorization Server

    User->>Client: Acessa aplicação
    Client->>AuthServer: Redirect /oauth2/authorize
    AuthServer->>User: Solicita autenticação
    User->>AuthServer: Credenciais
    AuthServer->>Client: Redirect com Authorization Code
    Client->>AuthServer: POST /oauth2/token
    AuthServer->>Client: Access Token
    Client->>User: Usuário autenticado
```

## Fluxo OAuth2 — Client Credentials

```mermaid
sequenceDiagram
    participant ServiceA
    participant AuthServer as Authorization Server
    participant ServiceB as Resource Server

    ServiceA->>AuthServer: POST /oauth2/token (client_credentials)
    AuthServer->>ServiceA: Access Token
    ServiceA->>ServiceB: Request com Bearer Token
    ServiceB->>ServiceB: Valida JWT (JWKS)
    ServiceB->>ServiceA: Response autorizado
```

## Arquitetura típica com Resource Server

```mermaid
flowchart LR

ClientApp["Cliente OAuth2 (Spring Boot)"]
AuthServer["Authorization Server"]
API["Resource Server (API protegida)"]

ClientApp -->|Solicita Token| AuthServer
AuthServer -->|Access Token| ClientApp
ClientApp -->|Bearer Token| API
API -->|Validação JWT| AuthServer
```

## Conclusão

A configuração `spring.security.oauth2.client` permite que aplicações Spring atuem como **clientes OAuth2 ou OpenID Connect**, integrando-se com provedores de identidade externos de forma declarativa por meio do `application.yaml`.

Essa abordagem simplifica a integração com **Authorization Servers**, reduzindo a necessidade de configuração manual e permitindo que aplicações Spring participem de arquiteturas modernas baseadas em **identidade federada, autenticação delegada e comunicação segura entre serviços**.




