## 332. Obter Lista como Objeto Jackson

Nesta aula veremos **outra técnica para trabalhar com payloads JSON desconhecidos** ao consumir APIs utilizando `WebClient`.

Nas aulas anteriores vimos duas abordagens:

1. Retornar o JSON como **`String`**
2. Converter o JSON para **`Map`**

Agora vamos explorar uma terceira abordagem utilizando **`JsonNode` da biblioteca Jackson**.

---

## Utilizando `JsonNode` do Jackson

Uma alternativa muito poderosa quando estamos lidando com **JSON de estrutura desconhecida** é utilizar a classe:

```java
JsonNode
```

Essa classe faz parte da biblioteca **Jackson** e representa **uma árvore de objetos JSON em memória**.

Na prática, o Jackson converte o payload JSON retornado pela API para um **objeto Java do tipo `JsonNode`**, que permite navegar dinamicamente pela estrutura do JSON.

Essa abordagem oferece várias vantagens em relação ao uso de `Map`.

O `JsonNode` fornece **diversos métodos utilitários** que facilitam o acesso e manipulação dos dados JSON.

Por exemplo:

* acessar propriedades específicas
* navegar pela estrutura do JSON
* pesquisar valores
* converter tipos
* percorrer listas

Esses recursos tornam o `JsonNode` **mais poderoso e conveniente que um `Map` simples**.

---

## Formatação do JSON

No exemplo apresentado, utilizamos o método:

```java
toPrettyString()
```

Esse método gera uma **representação formatada (pretty print)** do JSON.

Ou seja, ele imprime o JSON no console de forma organizada, com identação e quebra de linhas, facilitando muito a leitura.

Isso é especialmente útil durante:

* debugging
* inspeção de payloads
* desenvolvimento inicial de integrações

---

## Implementando o método no cliente

Para implementar essa funcionalidade, adicionamos um novo método no `BeerClient`:

```java
listBeersJsonNode()
```

Esse método retorna:

```java
Flux<JsonNode>
```

Assim como nos exemplos anteriores, continuamos utilizando o **modelo reativo do WebFlux**.

Cada elemento retornado pela API será convertido para um **`JsonNode` dentro de um `Flux`**.

---

## Conversão automática realizada pelo WebClient

Na implementação do método, configuramos o `WebClient` para converter automaticamente o payload JSON retornado pela API.

O fluxo conceitual da chamada permanece o mesmo:

1. `get()`
2. `uri()`
3. `retrieve()`
4. `bodyToFlux(...)`

A diferença está no tipo especificado na conversão:

```java
bodyToFlux(JsonNode.class)
```

Ao fazer isso, o **Spring utiliza o Jackson internamente** para converter o JSON retornado pela API em objetos `JsonNode`.

Assim, cada objeto JSON retornado pelo endpoint `/api/v3/beer` será transformado em um **nó da árvore JSON representado por `JsonNode`**.

---

## Executando o teste

Após implementar o método, executamos o teste para verificar o comportamento da aplicação.

Durante o teste:

* chamamos `listBeersJsonNode()`
* consumimos o `Flux` com `subscribe()`
* imprimimos o JSON formatado utilizando `toPrettyString()`

O resultado exibido no console é um **JSON formatado e organizado**, como no exemplo:

```json
{
  "id" : "...",
  "beerName" : "Sunshine City",
  "beerStyle" : "IPA",
  "upc" : "9012",
  "quantityOnHand" : 144,
  "price" : 13.99,
  "createdDate" : "...",
  "lastModifiedDate" : "..."
}
```

Cada objeto retornado pela API é convertido em um **`JsonNode` independente dentro do `Flux`**.

---

## Explorando os recursos do `JsonNode`

O `JsonNode` oferece uma grande variedade de métodos para manipulação e navegação do JSON.

Algumas possibilidades incluem:

* acessar propriedades específicas
* pesquisar valores dentro da estrutura
* navegar por arrays JSON
* converter valores para tipos Java
* percorrer listas de elementos

Esses recursos tornam o `JsonNode` uma ferramenta extremamente útil quando precisamos trabalhar com JSON de forma **dinâmica e flexível**.

Por esse motivo, é altamente recomendável explorar a API do `JsonNode` e conhecer os métodos disponíveis.

---

## Quando utilizar `JsonNode`

O uso de `JsonNode` é especialmente indicado quando:

* o **formato do JSON é desconhecido**
* a **estrutura do payload pode mudar**
* não queremos criar **DTOs fortemente tipados**
* precisamos **navegar dinamicamente pelo JSON**

Nesses cenários, `JsonNode` oferece **mais flexibilidade e recursos que o uso de `Map`**.

---

## Recapitulando

Nesta aula aprendemos mais uma estratégia para trabalhar com respostas JSON em um `WebClient`.

Agora temos três abordagens possíveis:

### 1. Retornar JSON como texto

```java
Flux<String>
```

Utilizado quando queremos apenas **visualizar o payload bruto**.

---

### 2. Converter JSON para `Map`

```java
Flux<Map>
```

Útil quando precisamos trabalhar com os dados em Java, mas **sem definir um modelo de dados fixo**.

---

### 3. Converter JSON para `JsonNode`

```java
Flux<JsonNode>
```

Abordagem mais poderosa quando precisamos **navegar dinamicamente pela estrutura do JSON**, utilizando os utilitários fornecidos pelo Jackson.

---

## Nota de atualização de versão

No ambiente atualizado (**Spring Framework 7**, **Spring Boot 4**, **Jackson 3.1.0**), a classe `JsonNode` passou a ser importada do namespace:

```java
tools.jackson.databind.JsonNode
```

em vez do namespace tradicional:

```java
com.fasterxml.jackson.databind.JsonNode
```

Essa mudança ocorre devido à reorganização dos artefatos da biblioteca **Jackson 3.x**, que passou a utilizar o prefixo `tools.jackson`.

