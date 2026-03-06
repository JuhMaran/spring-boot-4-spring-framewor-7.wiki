Neste vídeo, faremos uma visão geral de **OAuth 2** e **JWT tokens**.

## OAuth 2 — visão geral

O **OAuth 2** é um **framework de autorização** amplamente utilizado na web. Ele permite conceder **acesso limitado a recursos sem fornecer acesso completo à conta do usuário**.

Diversas organizações utilizam OAuth 2, como:

* Google
* Facebook
* GitHub

Você provavelmente já viu algo como **“Sign in with Google”** ou **“Sign in with Facebook”**. Esse mecanismo utiliza **OAuth 2 internamente**.

Isso permite conceder acesso a uma aplicação de terceiros para **agir em seu nome**.

### Papéis principais no OAuth

Existem alguns papéis fundamentais:

| Papel                | Descrição                                                     |
| -------------------- | ------------------------------------------------------------- |
| Resource Owner       | Usuário que concede acesso                                    |
| Client               | Aplicação que solicita acesso                                 |
| Resource Server      | Servidor que hospeda os recursos                              |
| Authorization Server | Servidor responsável por autenticar o usuário e emitir tokens |

## Fluxo abstrato do OAuth 2

O fluxo geral ocorre da seguinte forma:

1. A aplicação solicita autorização.
2. O **resource owner** aprova o acesso.
3. A autorização é enviada ao **authorization server**.
4. O servidor valida a identidade do usuário.
5. O servidor emite um **access token**.
6. O cliente apresenta esse token ao **resource server**.
7. O resource server valida o token.
8. Se o token for válido, o acesso ao recurso é concedido.

## Tipos de fluxo no OAuth 2

Existem vários fluxos diferentes:

| Fluxo                   | Uso                                 |
| ----------------------- | ----------------------------------- |
| Authorization Code      | Aplicações web server-side          |
| Client Credentials      | Comunicação entre serviços          |
| Resource Owner Password | Aplicações altamente confiáveis     |
| Implicit                | Aplicações web com redirecionamento |
| Hybrid                  | Aplicações de longa duração         |
| Device Authorization    | Dispositivos como Apple TV          |
| PKCE                    | Proof Key for Code Exchange         |

Neste curso, **focaremos no fluxo:**

**Client Credentials + JWT**

Esse é um dos fluxos **mais comuns ao trabalhar com APIs REST**.

## JWT (JSON Web Token)

JWT significa **JSON Web Token**.

Algumas pessoas pronunciam como **“jot”**, embora a sigla **JWT** também seja amplamente utilizada.

O padrão segue a especificação:

**RFC 7519**

Esse padrão define a estrutura do token.

### REST é stateless

Diferentemente de aplicações web tradicionais:

* não usamos **cookies com session id**
* cada requisição deve ser **autossuficiente**

Por isso o **token se torna essencial**.

O **JWT contém:**

* informações do usuário
* papéis ou permissões
* metadados de autenticação

## Estrutura do JWT

Um JWT possui **três partes**:

1. Header
2. Payload
3. Signature

Essas partes são **codificadas em Base64**.

### Assinatura do token

Os tokens JWT são **assinados digitalmente** para impedir alterações.

Existem duas abordagens principais:

#### Criptografia Simétrica

* usa **uma única chave**
* precisa ser compartilhada entre todos os sistemas

Desvantagem:
a chave secreta precisa ser distribuída.

#### Criptografia Assimétrica

Utiliza um **par de chaves**:

* **private key**
* **public key**

Funcionamento:

1. O **authorization server assina o token com a private key**
2. O **resource server valida o token usando a public key**

A public key **não permite alterar o token nem reconstruir a private key**.

## Validação do Token

Fluxo de validação:

1. Authorization server assina o JWT com a **private key**
2. Resource server solicita a **public key**
3. Resource server valida a assinatura
4. Se for válida, o token é confiável

Uma vantagem importante:

Após obter a **public key**, o resource server pode **cachear essa chave**.

Assim, não é necessário consultar o authorization server em **todas as requisições**, o que melhora significativamente a performance.

## OAuth 2 vs HTTP Basic

### HTTP Basic

* credenciais enviadas em **todas as requisições**
* username e password transmitidos via header HTTP
* pode ser comprometido facilmente
* não possui conceito de **roles nativas**

### OAuth 2

Características:

* credenciais são enviadas **somente ao authorization server**
* tokens são usados nas requisições
* credenciais **não podem ser extraídas do token**
* suporta **scopes (permissões)**

Os **scopes** funcionam como **roles de segurança**.

Assim, ao receber um token, o sistema sabe:

* quem fez a requisição
* quais permissões foram concedidas

Isso permite **controle fino de acesso a recursos**.