Nesta aula configuramos o **Swagger Request Validator** para trabalhar com **RestAssured**.

O primeiro passo é disponibilizar a **especificação OpenAPI** para os testes.

Na seção anterior, o **springdoc** estava gerando automaticamente o arquivo OpenAPI no diretório:

```
target/
```

Entretanto, os testes não devem depender do processo de build.

Portanto, copiamos o arquivo:

```
oa3.yml
```

para:

```
src/test/resources
```

Estrutura resultante:

```
src
 └── test
      └── resources
           └── oa3.yml
```

---

### Criando o Filtro de Validação

Criamos um `OpenApiValidationFilter`:

```java
OpenApiValidationFilter filter =
    new OpenApiValidationFilter(
        OpenApiInteractionValidator
            .createForSpecificationUrl("/oa3.yml")
            .build()
    );
```

Esse filtro irá:

* interceptar **requests**
* interceptar **responses**
* validar ambos contra a **especificação OpenAPI**

Fluxo de validação:

```mermaid
flowchart LR
A[Teste RestAssured] --> B[OpenApiValidationFilter]
B --> C[OpenAPI Specification oa3.yml]
B --> D[Request HTTP]
B --> E[Response HTTP]
C --> F[Validação]
D --> F
E --> F
```

---

### Aplicando o Filtro no Teste

Adicionamos o filtro ao teste:

```java
given().contentType(ContentType.JSON)
    .when()
    .filter(filter)
    .get("/api/v1/beer")
    .then()
    .assertThat().statusCode(200);
```

---

### Falha de Validação

Ao executar o teste, ocorre uma falha de validação.

O erro indica que o **formato da data retornada pela API não corresponde ao formato definido na especificação OpenAPI**.

Existem duas opções para resolver esse problema:

1. Corrigir a **especificação OpenAPI**
2. Configurar uma **whitelist de validação**

Para fins didáticos, será utilizada a segunda abordagem na próxima aula.