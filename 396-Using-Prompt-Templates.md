Nesta aula, é introduzido o uso de *prompt templates*.

Criamos um novo `record`:

* `GetCapitalRequest` → contém `stateOrCountry`

Um novo endpoint `/capital` é criado para consultar a capital de um estado ou país.

Inicialmente, a abordagem utilizada foi simples:

* Concatenação de strings:

  ```
  What is the capital of {stateOrCountry}?
  ```

Embora funcional, essa abordagem não é flexível.

### Uso de Templates (`.st`)

O Spring AI permite utilizar arquivos de template (`.st`) com placeholders.

Exemplo:

```st
What is the capital of {stateOrCountry}?
```

Esse arquivo é carregado como um `Resource` usando `@Value`.

No serviço:

* Criamos um `PromptTemplate` com o recurso
* Passamos os parâmetros via `Map.of(...)`
* O valor de `{stateOrCountry}` é substituído dinamicamente

### Benefícios

* Separação entre lógica e texto do prompt
* Reutilização
* Maior flexibilidade

Essa abordagem permite múltiplos parâmetros e maior controle sobre o prompt enviado ao modelo.