Nesta aula veremos **como utilizar OpenAPI no desenvolvimento com Spring Boot**.

Existem diversas ferramentas disponíveis para **geração de especificações OpenAPI em aplicações Spring**.

## SpringFox

O **SpringFox** foi por muito tempo uma das principais bibliotecas utilizadas.

Originalmente, ele foi criado para:

* **Swagger**
* **OpenAPI 2**

Entretanto, o projeto aparentemente **não está mais ativo**.

A última versão foi lançada em **2020**, e o repositório aparenta estar inativo.

Portanto:

* Caso seja necessário trabalhar com **OpenAPI 2 ou Swagger**, ele ainda pode ser utilizado.
* Porém, atualmente a comunidade Spring tem migrado para outra solução.

## Springdoc

A biblioteca atualmente mais recomendada é o **Springdoc**.

Principais características:

* Suporte completo ao **OpenAPI 3**
* Projeto **ativo e mantido**
* Parte do **OpenAPI Collective**

A **versão 2 do Springdoc** possui suporte para:

* **Spring Framework 6**
* **Spring WebFlux (aplicações reativas)**

## Testes com OpenAPI

Para validação da especificação OpenAPI durante testes, existe uma biblioteca bastante robusta chamada:

**Atlassian Swagger Request Validator**

Apesar do nome ainda conter **Swagger**, a biblioteca suporta:

* **OpenAPI 2**
* **OpenAPI 3**
* **OpenAPI 3.1**

Essa biblioteca funciona basicamente através de **filtros na cadeia MVC**, permitindo inspecionar:

* requisições HTTP
* respostas HTTP

e verificar se estão **em conformidade com a especificação OpenAPI**.

Limitações importantes:

* **Spring WebFlux não é suportado**
* **Spring Framework 6 ainda não possui suporte direto**

Entretanto, é possível contornar essa limitação utilizando outras ferramentas de teste.

## RestAssured

Uma dessas ferramentas é o **RestAssured**.

O **RestAssured** é um **framework Java para testes de APIs RESTful**.

Características:

* Não é específico do Spring
* Permite testar APIs HTTP de forma declarativa

Podemos integrar o **Swagger Request Validator** com **RestAssured**, obtendo a mesma validação da especificação OpenAPI.

Assim, mesmo sem suporte direto ao **Spring Framework 6**, ainda é possível validar a API utilizando essa combinação.

## OpenAPI Code Generation

Outra funcionalidade importante é a **geração automática de código a partir da especificação OpenAPI**.

Existem plugins disponíveis para:

* **Maven**
* **Gradle**

Esses plugins são extremamente úteis quando precisamos **consumir APIs de terceiros que fornecem uma especificação OpenAPI**.

A partir da especificação, é possível gerar:

* **código cliente**
* **server stubs**
* **modelos de dados (POJOs)**

### Geração de código cliente

O código cliente pode ser gerado:

* em um **projeto separado**
* ou em um **submódulo do projeto principal**

Quando a especificação OpenAPI possui boa qualidade, o código gerado costuma ser **bastante utilizável em projetos reais**.

### Geração de Server Stubs

Também é possível gerar **server stubs**, que funcionam como um **ponto de partida para implementação do servidor**.

Embora normalmente esse código não seja utilizado diretamente em produção, ele acelera significativamente o início do desenvolvimento.

### Geração de POJOs

Outra utilização comum é a geração de:

* **POJOs de requisição**
* **POJOs de resposta**

Em projetos corporativos, é comum criar:

* um **módulo separado**
* publicar esse módulo como **JAR**

Dessa forma, múltiplos **microservices** podem compartilhar os mesmos modelos de dados.

Por exemplo:

```text
Microservice A  ---> usa modelos compartilhados
Microservice B  ---> usa modelos compartilhados
Microservice C  ---> usa modelos compartilhados
```

Todos os serviços utilizam **as mesmas classes geradas a partir da especificação OpenAPI**, evitando duplicação e inconsistência.

## Boas Práticas

Algumas boas práticas reforçadas pelo instrutor:

### Utilizar Spec First Development

Criar primeiro a **especificação OpenAPI** e implementar o código com base nela.

### Utilizar OpenAPI Code Generator

Sempre que possível, gerar automaticamente:

* **clients**
* **modelos de dados**

### Compartilhar modelos gerados

Publicar os **POJOs gerados em um JAR compartilhado**, especialmente em arquiteturas de **microservices**.

### Validar a API com Swagger Request Validator

Utilizar validação programática para garantir que:

* a implementação da API
* está em conformidade com
* a **especificação OpenAPI**

Essa validação pode ser realizada em:

* **testes de integração**
* **Pact Contracts**
* **testes com RestAssured**