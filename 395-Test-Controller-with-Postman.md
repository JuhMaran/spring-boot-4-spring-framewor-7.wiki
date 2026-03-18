Nesta aula, testamos a aplicação utilizando o Postman.

Antes do teste, dois ajustes foram necessários no controller:

1. Adicionar o caminho no `@PostMapping`:
   * Endpoint: `/ask`
2. Adicionar a anotação `@RequestBody`:
   * Necessária para fazer o *binding* do corpo da requisição ao `record Question`

Após iniciar a aplicação (porta padrão `8080`), realizamos uma requisição POST para:

```
http://localhost:8080/ask
```

Com um JSON válido contendo a propriedade `question`.

O fluxo da requisição é:

1. Cliente → Controller
2. Controller → Service
3. Service → OpenAI
4. OpenAI → Service → Controller → Cliente

Foi possível observar que:

* O modelo pode retornar respostas diferentes para a mesma pergunta
* Às vezes retorna apenas uma palavra
* Outras vezes retorna uma frase completa

Isso ocorre devido ao comportamento não determinístico dos modelos de linguagem.

Também foi adicionado um `System.out.println` para visualizar o tráfego no console.

Resumo das correções:

* Inclusão do path `/ask`
* Uso de `@RequestBody`