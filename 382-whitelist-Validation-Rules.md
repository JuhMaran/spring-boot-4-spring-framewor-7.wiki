Nesta aula configuramos uma **whitelist de validação**.

Isso permite **ignorar determinados erros de validação**.

Embora a prática ideal seja corrigir a especificação OpenAPI, utilizaremos essa abordagem para demonstrar como configurar exceções.

Criamos a whitelist:

```java
.withWhitelist(
    ValidationErrorsWhitelist.create()
        .withRule(
            "Ignore Response Body Unexpected",
            messageHasKey("validation.response.body.unexpected")
        )
)
```

Essa regra ignora erros com a chave:

```
validation.response.body.unexpected
```

Exemplo de erro ignorado:

```text
No response body is expected but one was found.
```

---

### Fluxo com Whitelist

```mermaid
flowchart LR
A[Teste RestAssured] --> B[OpenApiValidationFilter]
B --> C[Validação OpenAPI]
C --> D{Erro encontrado?}
D -->|Sim| E[Verificar Whitelist]
E -->|Ignorado| F[Teste continua]
E -->|Não ignorado| G[Teste falha]
D -->|Não| H[Teste aprovado]
```

---

### Resultado Final

Agora o teste executa corretamente:

* O **RestAssured** realiza a requisição
* O **Swagger Request Validator** valida a request e response
* Erros específicos podem ser ignorados por meio da **whitelist**

Esse processo permite garantir que a **API implementada corresponde à especificação OpenAPI publicada pela organização**.

Também é possível criar testes para **todos os endpoints do controller**, garantindo que qualquer divergência entre implementação e especificação cause **falha no pipeline de testes**.
