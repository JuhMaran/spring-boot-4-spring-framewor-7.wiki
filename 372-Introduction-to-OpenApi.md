Nesta aula, discutiremos o **OpenAPI**.

O **OpenAPI** é um **padrão de especificação utilizado para descrever APIs RESTful**.

Essa especificação é representada por um **documento estruturado**, normalmente escrito em **JSON ou YAML**, que deve obedecer a um **schema específico**.

Isso significa que o documento possui **uma estrutura formal definida**, que deve seguir um formato padronizado.

O OpenAPI é utilizado para definir diversos aspectos de uma API, incluindo:

* **Endpoints da API**
* **Métodos de autenticação**
* **Parâmetros**
* **Corpos de requisição**
* **Corpos de resposta**

Além desses elementos, o OpenAPI também pode definir diversas outras informações relacionadas ao funcionamento da API.

## Origem do OpenAPI

A origem do OpenAPI remonta ao **Swagger**, criado em **2010**.

Em **2015**, o projeto **Swagger** foi adquirido pela empresa **SmartBear Software**, que realizou duas mudanças importantes:

* Lançou a **versão 2.0** da especificação
* Renomeou o projeto para **OpenAPI**

Durante algum tempo, os termos **Swagger** e **OpenAPI** foram utilizados de forma intercambiável.

Entretanto, a partir do **OpenAPI 3**, o nome **Swagger foi completamente abandonado** para a especificação.

A SmartBear também criou uma organização chamada **OpenAPI Initiative**, que reúne grandes empresas da indústria de tecnologia, como:

* Apigee
* IBM
* Capital One
* Google
* Microsoft
* PayPal
* Intuit

Em **fevereiro de 2021**, foi lançada a **versão 3.1 do OpenAPI**, que trouxe melhorias importantes, incluindo:

* maior alinhamento com **JSON Schema**
* suporte a **Webhooks**

Frequentemente o OpenAPI é abreviado como **OA3**, referindo-se ao **OpenAPI 3.x**.

Hoje, o OpenAPI possui **ampla adoção na indústria** e vem se consolidando como **o padrão de fato para definição de APIs**.

Ele também serve como **fonte para documentação rica e interativa**, pois diversos frameworks são capazes de **gerar portais de documentação automaticamente a partir da especificação**.

Outro recurso importante é o **OpenAPI Generator**, que permite:

* gerar **clients**
* gerar **server stubs**

para praticamente todas as linguagens de programação populares.

Além disso, existe uma **grande comunidade open source** em torno do OpenAPI, oferecendo ferramentas e bibliotecas para diversas plataformas.

## Code First Development com OpenAPI

Existem duas abordagens principais para trabalhar com OpenAPI.

A primeira delas é chamada de **Code First**.

Nessa abordagem:

* A **especificação OpenAPI é gerada automaticamente a partir do código-fonte**.
* Bibliotecas utilizam **reflection** para analisar classes e métodos da aplicação.
* A especificação é gerada com base nos **controllers e modelos existentes**.

Essa abordagem possui algumas vantagens:

* É útil para **gerar rapidamente uma especificação inicial em projetos existentes**
* A especificação **sempre estará alinhada ao código-fonte**
* O código pode ser **anotado para enriquecer a documentação gerada**

### Problemas da abordagem Code First

Apesar das vantagens, essa abordagem apresenta algumas limitações:

1. **Especificação gerada tende a ser mínima**

A especificação gerada automaticamente costuma conter apenas as informações básicas.

2. **Poluição do código-fonte**

Para melhorar a documentação gerada, é necessário adicionar **anotações extras**, o que pode deixar o código mais poluído.

3. **Dificuldade em detectar breaking changes**

Como a especificação é sempre gerada a partir do código, ela sempre refletirá exatamente o que o código faz. Assim, mudanças incompatíveis na API podem não ser facilmente detectadas.

4. **Ausência de uma única fonte de verdade**

Em muitas organizações surge a dúvida:

Qual é a fonte oficial que define o comportamento da API?

* O código?
* Um ticket no Jira?
* Um e-mail?
* Uma página wiki?

Quando a especificação é gerada apenas a partir do código, pode ser difícil responder a essa pergunta.

## Specification First Development

A segunda abordagem é chamada **Spec First Development**.

Nesse modelo:

* A **especificação OpenAPI é criada primeiro**
* A especificação torna-se **um contrato formal da API**

Isso significa que a especificação passa a ser a **fonte única de verdade (Single Source of Truth)**.

Essa abordagem também permite **desenvolvimento paralelo**.

Por exemplo:

* A equipe responsável pelo **backend** pode começar a implementar o servidor.
* A equipe responsável pelo **cliente** pode começar a desenvolver o consumo da API.

Ambos trabalham **baseados na mesma especificação**.

Outro benefício importante é que **especificações criadas manualmente tendem a ser muito mais ricas em conteúdo** do que aquelas geradas automaticamente a partir do código.

## Boas Práticas

Algumas boas práticas recomendadas ao trabalhar com OpenAPI:

### Escrever a especificação primeiro

Sempre que possível, utilize a abordagem **Spec First**.

### Incluir metadados ricos na especificação

O OpenAPI suporta **Markdown**, permitindo criar documentação detalhada e amigável para os usuários da API.

### Utilizar recursos do JSON Schema

Para definir:

* propriedades esperadas
* tipos de dados
* campos obrigatórios
* restrições de validação

Exemplos de restrições:

* tamanho mínimo ou máximo
* formatos de data
* padrões de string

### Utilizar OpenAPI Generator

Sempre que possível, utilize o **OpenAPI Generator** para gerar:

* clients
* server stubs
* modelos de dados

### Validar a API com testes

Ferramentas podem ser utilizadas para verificar automaticamente se:

* requisições
* respostas

estão **em conformidade com a especificação OpenAPI**.