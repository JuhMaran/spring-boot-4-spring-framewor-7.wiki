## 336. Query Parameters

Nesta aula vamos implementar uma nova funcionalidade no cliente HTTP: **buscar cervejas filtrando pelo
estilo (`beerStyle`)**.

Diferente das aulas anteriores, onde utilizamos **path variables**, agora iremos trabalhar com **query parameters**.

Essa é uma técnica muito comum em APIs REST quando precisamos **filtrar resultados**.

## Diferença entre Path Variables e Query Parameters

Até agora utilizamos URLs como:

```text
/api/v3/beer/{beerId}
```

Nesse caso, o identificador faz parte do **path da URL**.

Já os **query parameters** são adicionados ao final da URL, após o símbolo `?`.

Por exemplo:

```text
/api/v3/beer?beerStyle=Pale Ale
```

Nesse formato:

* `beerStyle` é o nome do parâmetro
* `Pale Ale` é o valor utilizado para o filtro

Esse tipo de parâmetro é muito comum em operações como:

* filtros
* paginação
* ordenação
* busca

## Implementando o método `getBeerByBeerStyle`

Para implementar essa funcionalidade criamos um novo método no `BeerClient` chamado:

```java
getBeerByBeerStyle(String beerStyle)
```

Esse método retorna:

```java
Flux<BeerDTO>
```

Utilizamos `Flux` porque **o resultado pode conter várias cervejas com o mesmo estilo**.

## Construindo a requisição com `WebClient`

Assim como nas implementações anteriores, utilizamos o `WebClient` para fazer a requisição HTTP.

A chamada começa com:

```java
webClient.get()
```

Em seguida utilizamos o método `uri()` com um **URI Builder**.

O `uriBuilder` permite montar dinamicamente a URL da requisição.

## Definindo o Path da requisição

Mesmo utilizando query parameters, ainda precisamos definir o **endpoint base da API**.

Nesse caso utilizamos o path:

```java
/api/v3/beer
```

Esse é o endpoint responsável por retornar a lista de cervejas.

## Adicionando o Query Parameter

Após definir o path, adicionamos o filtro utilizando o método:

```java
queryParam("beerStyle",beerStyle)
```

Aqui temos dois elementos importantes:

* `"beerStyle"` → nome do parâmetro esperado pela API
* `beerStyle` → valor recebido pelo método

O `uriBuilder` irá montar automaticamente a URL final.

Por exemplo, se chamarmos o método com:

```java
getBeerByBeerStyle("Pale Ale")
```

A URL gerada será:

```text
/api/v3/beer?beerStyle=Pale%20Ale
```

O encoding da URL é feito automaticamente pelo `uriBuilder`.

## Executando a requisição

Após montar a URL, executamos a requisição utilizando:

```java
retrieve()
```

Em seguida utilizamos:

```java
bodyToFlux(BeerDTO .class)
```

Isso informa ao Spring que o payload JSON retornado pela API deve ser:

1. recebido pelo `WebClient`
2. desserializado pelo Jackson
3. convertido em objetos `BeerDTO`

Como o resultado pode conter vários registros, o retorno será um **`Flux<BeerDTO>`**.

## Testando a implementação

Para validar o funcionamento, foi criado um teste que chama o método:

```java
getBeerByBeerStyle("Pale Ale")
```

Esse teste faz o `subscribe()` no `Flux` e imprime os resultados no console.

A saída esperada será semelhante a:

```text
BeerDTO(... beerName=Galaxy Cat, beerStyle=Pale Ale ...)
BeerDTO(... beerName=Crank, beerStyle=Pale Ale ...)
```

Observe que apenas **duas cervejas foram retornadas**.

Isso ocorre porque o banco de dados possui três registros, mas **somente duas possuem o estilo `Pale Ale`**.

A terceira cerveja foi filtrada pela query parameter.

## Como o `uriBuilder` monta a URL

O `uriBuilder` simplifica bastante a construção da URL final.

Internamente ele gera algo equivalente a:

```text
/api/v3/beer?beerStyle=Pale%20Ale
```

Ou seja:

* adiciona o `?`
* concatena o parâmetro
* faz o encoding do valor

Isso evita problemas comuns como:

* concatenação manual de strings
* erros de encoding
* erros de formatação da URL

## Recapitulando os conceitos da aula

Nesta aula aprendemos como trabalhar com **query parameters utilizando `WebClient`**.

Os principais pontos foram:

* criação do método `getBeerByBeerStyle`
* utilização de `Flux<BeerDTO>` para múltiplos resultados
* construção dinâmica de URLs com `uriBuilder`
* uso do método `queryParam()` para adicionar parâmetros na URL
* conversão automática do JSON para `BeerDTO` com `bodyToFlux()`

Essa abordagem é amplamente utilizada em APIs REST para implementar **filtros de consulta**.