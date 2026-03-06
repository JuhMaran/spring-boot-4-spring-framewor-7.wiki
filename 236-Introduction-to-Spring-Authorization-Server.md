Na tela temos a página oficial do **Spring Authorization Server**.

Esse projeto atingiu **General Availability (GA)** pouco antes da gravação do curso, lançando a versão:

**1.0.0**

Isso significa que o **Spring Team considera o projeto pronto para uso em produção**.

Embora ainda existam funcionalidades planejadas, o servidor já possui diversos recursos.

## Principais funcionalidades

O Spring Authorization Server implementa:

* **OAuth 2.1 Authorization Framework**
* **OpenID Connect**
* múltiplos formatos de token
* endpoints de protocolo OAuth
* suporte a **JWT self-contained**

Neste curso utilizaremos especificamente:

**Client Credentials Grant + JWT**

## Endpoints do Authorization Server

O servidor expõe endpoints importantes, como:

* emissão de tokens
* validação de tokens
* endpoint de **JWKS**
* endpoint de introspecção
* endpoints OpenID Connect

O **resource server** utiliza esses endpoints para:

* obter a **public key**
* validar tokens JWT

## Objetivo desta seção

Nesta seção iremos:

1. Criar um **Spring Authorization Server básico**
2. Configurar **Client Credentials Flow**
3. Gerar um **JWT token**
4. Posteriormente utilizar esse token em um **resource server**

Seguiremos inicialmente a configuração **minimal** recomendada na documentação oficial.