Neste vídeo, criamos um serviço para interagir com a API da OpenAI utilizando Spring AI.

### Criação da interface

Criamos a interface `OpenAIService`:

* Define o contrato da aplicação
* Possui o método:

```java
String getAnswer(String question);
```

## Implementação do serviço

Criamos a classe `OpenAIServiceImpl`:

* Anotada com `@Service`
* Implementa a interface `OpenAIService`
* Recebe uma instância de `ChatModel` via injeção de dependência

## Funcionamento do método

O método `getAnswer(String question)` executa os seguintes passos:

1. Cria um `PromptTemplate` com a pergunta recebida
2. Gera um `Prompt`
3. Envia o prompt para o modelo via `ChatModel`
4. Recebe um `ChatResponse`
5. Extrai o conteúdo textual da resposta

Fluxo resumido:

* Entrada: `String question`
* Processamento:
  * `PromptTemplate` → `Prompt`
  * `ChatModel.call()`
* Saída:
  * Texto retornado pela API

### Teste da aplicação

Foi criado um teste com `@SpringBootTest`:

* Injeta o `OpenAIService`
* Executa o método `getAnswer()`
* Exibe o resultado no console

Exemplo de uso:

```java
String answer = openAIService.getAnswer("Create JSON for the following: ...");
```

## Observações importantes

* O Spring AI fornece automaticamente a configuração do `ChatModel`
* A chave da API é utilizada automaticamente via variável de ambiente
* O cliente de chat já vem pré-configurado

## Avisos durante execução

Durante o teste, podem aparecer avisos como:

* Conflito de `JSONObject` no classpath
* Avisos relacionados ao `ByteBuddy` (Mockito)

Esses avisos:

* Não impactam a execução
* Podem ser ignorados neste contexto

## Resultado

* A aplicação consegue se comunicar com a API OpenAI
* Um modelo LLM é utilizado para gerar respostas
* O serviço encapsula a lógica de interação com a IA

## Resumo geral

* Criamos uma interface e uma implementação de serviço
* Utilizamos `ChatModel` para comunicação com o modelo de IA
* Construímos prompts dinamicamente
* Recebemos e processamos respostas da API