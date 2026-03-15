Documento Técnico

## OAuth2, JWT e Spring Authorization Server

Material de estudo baseado nas aulas da seção sobre **Authorization Server** usando **Spring Security** e **OAuth2**.

# 1. Introdução à Segurança em APIs

Aplicações **REST** normalmente são **stateless**, ou seja, **não armazenam sessão no servidor**.
Cada requisição precisa conter todas as informações necessárias para autenticação e autorização.

Existem diversas estratégias para proteger APIs:

| Método                    | Características                     |
|---------------------------|-------------------------------------|
| HTTP Basic Authentication | simples, mas pouco seguro           |
| API Keys                  | comum em APIs públicas              |
| OAuth2                    | padrão moderno para autorização     |
| JWT Tokens                | mecanismo de autenticação stateless |

Neste material focaremos na arquitetura moderna baseada em:

* OAuth2
* JWT
* Authorization Server
* Resource Server

# 2. HTTP Basic Authentication

Antes de entender OAuth2, é importante revisar o mecanismo básico de autenticação HTTP.

## Funcionamento

No **HTTP Basic Authentication**, o cliente envia as credenciais em cada requisição.

Exemplo de header:

```
Authorization: Basic base64(username:password)
```

O valor enviado é apenas **codificado em Base64**, não criptografado.

### Problema de Segurança

Qualquer pessoa que intercepte o tráfego pode **decodificar facilmente** as credenciais.

Por isso, HTTP Basic **só deve ser usado com HTTPS**.

# 3. OAuth2

## Definição

OAuth2 é um **framework de autorização** que permite que aplicações obtenham acesso limitado a recursos sem compartilhar
credenciais do usuário.

Especificação:

* OAuth 2.0

Esse modelo é amplamente utilizado por empresas como:

* Google
* Facebook
* GitHub

Exemplo comum:

```
Sign in with Google
```

# 4. Papéis no OAuth2

O OAuth2 define quatro atores principais:

| Papel                | Descrição                        |
|----------------------|----------------------------------|
| Resource Owner       | usuário que possui os dados      |
| Client               | aplicação que solicita acesso    |
| Authorization Server | autentica e emite tokens         |
| Resource Server      | servidor que hospeda os recursos |

# 5. Fluxo Geral do OAuth2

Fluxo abstrato de autorização:

```mermaid
sequenceDiagram
    participant User
    participant Client
    participant AuthServer
    participant ResourceServer
    Client ->> AuthServer: Request Authorization
    User ->> AuthServer: Authenticate
    AuthServer -->> Client: Access Token
    Client ->> ResourceServer: Request Resource (Bearer Token)
    ResourceServer -->> Client: Protected Resource
```

# 6. Grant Types do OAuth2

OAuth2 possui diferentes tipos de fluxo.

| Grant Type              | Uso                        |
|-------------------------|----------------------------|
| Authorization Code      | aplicações web             |
| Client Credentials      | comunicação entre serviços |
| Resource Owner Password | apps altamente confiáveis  |
| Implicit                | aplicações SPA antigas     |
| Device Authorization    | dispositivos IoT           |
| PKCE                    | aplicações móveis          |

Neste curso utilizamos:

**Client Credentials Flow**

Esse fluxo é comum em **microservices e APIs server-to-server**.

# 7. JSON Web Token (JWT)

JWT significa:

**JSON Web Token**

Especificação:

* RFC 7519

JWT permite que a autenticação seja **stateless**, pois todas as informações necessárias estão dentro do próprio token.

# 8. Estrutura do JWT

Um token JWT possui três partes:

```
HEADER.PAYLOAD.SIGNATURE
```

Exemplo:

```
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9
.
eyJzdWIiOiIxMjM0NTY3ODkwIiwic2NvcGUiOiJyZWFkIn0
.
signature
```

## Header

Define o algoritmo utilizado.

Exemplo:

```json
{
  "alg": "RS256",
  "typ": "JWT"
}
```

## Payload

Contém os **claims** (informações).

Exemplos:

| Claim | Descrição                |
|-------|--------------------------|
| sub   | identificador do usuário |
| iss   | emissor do token         |
| exp   | data de expiração        |
| scope | permissões               |

## Signature

Garante que o token **não foi alterado**.

# 9. Assinatura de Tokens

Existem dois modelos principais.

## Criptografia Simétrica

Utiliza **uma única chave secreta**.

```
signature = sign(secret_key)
```

Problema:

* todos os serviços precisam conhecer a mesma chave.

## Criptografia Assimétrica

Utiliza **par de chaves**.

| Chave       | Uso           |
|-------------|---------------|
| Private Key | assinar token |
| Public Key  | validar token |

Fluxo:

```
Authorization Server → assina com private key
Resource Server → valida com public key
```

Vantagem:

A chave pública pode ser compartilhada sem comprometer segurança.

# 10. Validação do Token

Quando um **Resource Server** recebe um JWT:

1. Extrai o token do header
2. Obtém a **public key**
3. Verifica a assinatura
4. Valida expiração
5. Valida scopes

Se tudo estiver correto, o acesso é concedido.

# 11. Authorization Server

O **Authorization Server** é responsável por:

* autenticar usuários ou clientes
* emitir tokens
* expor chaves públicas
* gerenciar permissões

Implementação utilizada:

* Spring Authorization Server

Esse projeto é mantido pela:

* Spring Team

# 12. Endpoints do Authorization Server

Alguns endpoints importantes:

| Endpoint             | Função             |
|----------------------|--------------------|
| `/oauth2/token`      | emissão de tokens  |
| `/oauth2/introspect` | validação de token |
| `/oauth2/jwks`       | chave pública      |
| `/oauth2/authorize`  | autorização        |

# 13. Resource Server

O **Resource Server** é a API que protege os dados.

Ele precisa:

1. validar tokens
2. verificar permissões
3. liberar acesso ao recurso

No Spring, isso é feito com:

* Spring Security

# 14. Arquitetura Completa

```mermaid
flowchart LR
    Client[Client Application]
    Auth[Authorization Server]
    Resource[Resource Server]
    JWKS[Public Key Endpoint]
    Client -->|Request Token| Auth
    Auth -->|JWT Token| Client
    Client -->|Bearer Token| Resource
    Resource -->|Fetch Public Key| JWKS
    JWKS --> Resource
    Resource -->|Validate Token| Resource
    Resource -->|Return Data| Client
```

# 15. Client Credentials Flow

Esse fluxo ocorre quando **uma aplicação chama outra aplicação**.

Não existe usuário envolvido.

Exemplo de requisição:

```
POST /oauth2/token
```

Body:

```
grant_type=client_credentials
client_id=messaging-client
client_secret=secret
scope=message.read
```

Resposta:

```
{
 "access_token": "...",
 "token_type": "Bearer",
 "expires_in": 3600
}
```

# 16. Uso do Token

Após receber o token, o cliente chama a API protegida.

```
GET /api/messages
Authorization: Bearer <token>
```

O **Resource Server** valida o token antes de responder.

# 17. Uso de RestTemplate

O cliente pode obter o token programaticamente usando:

* RestTemplate

Exemplo simplificado:

```java
RestTemplate restTemplate = new RestTemplate();

ResponseEntity<TokenResponse> response =
  restTemplate.postForEntity(
    tokenUrl,
    request,
    TokenResponse.class
  );
```

Depois o token é incluído nas requisições HTTP.

# 18. Comparação: Basic Auth vs OAuth2

| Característica       | Basic Auth | OAuth2 |
|----------------------|------------|--------|
| Segurança            | baixa      | alta   |
| Uso de token         | não        | sim    |
| Escopo de permissões | não        | sim    |
| Stateless            | não        | sim    |
| Padrão da indústria  | não        | sim    |

# 19. Tecnologias Utilizadas

Stack do curso:

| Tecnologia                  | Uso                    |
|-----------------------------|------------------------|
| Java                        | linguagem              |
| Spring Boot                 | framework              |
| Spring Security             | segurança              |
| Spring Authorization Server | emissão de tokens      |
| JWT                         | autenticação stateless |
| H2 Database                 | persistência           |

# 20. Evolução da Stack Spring

Comparação entre a versão do curso e a atual.

| Tecnologia       | Curso | Atual  |
|------------------|-------|--------|
| Spring Boot      | 3.x   | 4.x    |
| Spring Framework | 6.x   | 7.x    |
| Java             | 17    | 25 LTS |

Principais mudanças:

* configuração **lambda DSL**
* melhor suporte a **AOT**
* melhorias em segurança

# 21. Resumo da Arquitetura

Fluxo completo:

1. Cliente solicita token
2. Authorization Server autentica cliente
3. Token JWT é gerado
4. Cliente chama API com Bearer Token
5. Resource Server valida assinatura
6. Se válido, recurso é retornado

# 22. Conclusão

A arquitetura baseada em **OAuth2 + JWT** oferece:

* segurança moderna
* autenticação stateless
* escalabilidade
* controle de permissões

Esse modelo é amplamente utilizado em:

* APIs REST
* microservices
* plataformas cloud