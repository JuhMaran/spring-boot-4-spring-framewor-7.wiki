Nesta aula, instruímos o modelo a retornar respostas em JSON.

### Template atualizado

```st
What is the capital of {stateOrCountry}? Response in JSON format without markdown tags with the name of the city in a property named `answer`.
```

### Processamento com Jackson

No serviço:

1. Recebemos a resposta como `String`
2. Utilizamos `ObjectMapper` para converter em JSON
3. Extraímos a propriedade `answer`

Fluxo:

* `String` → `JsonNode` → `answer` → `Answer`

Isso permite integrar facilmente com objetos Java.