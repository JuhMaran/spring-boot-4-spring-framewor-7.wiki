Nesta aula, iremos implementar um controller REST para a aplicação.

Inicialmente, é criado um novo pacote chamado `controllers` e, dentro dele, a classe `QuestionController`, anotada com `@RestController`.

Em seguida, são introduzidos os modelos da aplicação. Com as versões mais recentes do Java, utilizamos `records`, que são estruturas imutáveis e ideais para representar dados simples.

Criamos então:

* `Question`: um `record` contendo uma `String` chamada `question`
* `Answer`: um `record` contendo uma `String` chamada `answer`

Apesar de simples, esses `records` são suficientes para estruturar a comunicação da aplicação.

No controller, implementamos um endpoint que:

* Recebe uma `Question`
* Retorna um `Answer`

Esse controller depende do serviço `OpenAIService`, que é injetado via construtor. Como há apenas um construtor, o Spring realiza o *autowiring* automaticamente.

No serviço, implementamos a lógica que:

1. Extrai a pergunta (`question`)
2. Envia para o modelo via `PromptTemplate`
3. Recebe a resposta
4. Retorna um novo `Answer`

Esse fluxo estabelece a base da aplicação:

* Controller → recebe requisição
* Service → processa via OpenAI
* Model → estrutura os dados

A implementação é simples, mas suficiente para funcionamento inicial.
