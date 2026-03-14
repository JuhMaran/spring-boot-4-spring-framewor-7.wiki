## 331. Obter Lista como Java Map

Nesta aula vamos criar **uma nova implementação do `BeerClient`**.

Na aula anterior, o método implementado retornava um **`Flux<String>`**, ou seja, o **JSON completo retornava como texto**. Esse tipo de abordagem é útil quando queremos apenas visualizar rapidamente o conteúdo retornado pelo endpoint.

Entretanto, existe outra estratégia muito útil quando **não conhecemos a estrutura do JSON** ou quando **não queremos criar classes Java específicas para representar o payload**.

Nesse cenário, podemos converter o JSON diretamente para um **`Map` em Java**.

---

## Retornando dados como `Map`

Para isso, criamos um novo método no cliente, chamado:

```java
listBeerMap()
```

Esse método irá retornar:

```java
Flux<Map>
```

O comportamento será muito parecido com o método anterior. A diferença é que, em vez de converter a resposta para `String`, solicitamos que o `WebClient` converta automaticamente o JSON para um **objeto `Map`**.

Internamente, o **Spring utiliza o Jackson** para realizar essa conversão. Cada objeto JSON retornado pela API será convertido para um `Map`, onde:

* a **chave** representa o nome do campo
* o **valor** representa o valor correspondente no JSON

Isso significa que cada elemento da lista retornada pela API se tornará **um `Map` Java dentro de um `Flux`**.

---

## Evitando repetição de código

Durante a implementação percebemos que o caminho do endpoint estava sendo repetido várias vezes:

```
/api/v3/beer
```

Sempre que existe repetição desse tipo, é uma boa prática **extrair esse valor para uma constante**.

Utilizando o recurso de refatoração da IDE (`Introduce Constant`), criamos a constante:

```
BEER_PATH
```

Essa abordagem traz algumas vantagens importantes:

* evita **duplicação de código**
* facilita **manutenção futura**
* mantém **consistência no código**

Agora, sempre que precisarmos acessar o endpoint de cervejas, utilizaremos essa constante.

---

## Convertendo a resposta para `Map`

A chamada do `WebClient` continua seguindo a mesma sequência de operações:

1. `get()`
2. `uri()`
3. `retrieve()`
4. `bodyToFlux(...)`

A diferença está no tipo de retorno:

```java
bodyToFlux(Map.class)
```

Isso indica ao `WebClient` que cada elemento retornado pela API deverá ser convertido para um **`Map` Java**.

Como resultado, o método retornará:

```java
Flux<Map>
```

---

## Criando o teste

Assim como na aula anterior, criamos um teste apenas para **executar o cliente e observar o resultado retornado pela API**.

O objetivo do teste não é validar regras de negócio, mas sim **exercitar o cliente HTTP e visualizar os dados retornados**.

Ao executar o teste, podemos observar dois comportamentos diferentes.

### Resultado do método `listBeer()`

Nesse caso recebemos **uma única String contendo todo o JSON** retornado pela API:

```json
[
  {...},
  {...},
  {...}
]
```

Ou seja, o JSON é tratado apenas como **texto**.

---

### Resultado do método `listBeerMap()`

Aqui o comportamento é diferente.

Cada objeto da lista JSON é convertido para um **`Map` Java**:

```
{id=..., beerName=Sunshine City, beerStyle=IPA, ...}
{id=..., beerName=Galaxy Cat, beerStyle=Pale Ale, ...}
{id=..., beerName=Crank, beerStyle=Pale Ale, ...}
```

Nesse caso recebemos **vários elementos `Map` dentro do `Flux`**.

Isso permite navegar facilmente pelos dados utilizando a API de `Map` do Java.

---

## Quando utilizar `Map`

Utilizar `Map` para representar dados JSON pode ser extremamente útil em alguns cenários:

* quando **não conhecemos a estrutura do payload**
* quando o **JSON pode mudar com frequência**
* quando o **endpoint não é confiável ou está em evolução**
* quando não queremos criar **classes Java fortemente tipadas**

Como **Java é uma linguagem fortemente tipada**, normalmente preferimos utilizar **DTOs**.

Porém, quando a estrutura dos dados é incerta, o uso de `Map` oferece **maior flexibilidade**.

---

## Melhorando o teste com Awaitility

Na aula anterior utilizamos:

```java
Thread.sleep()
```

para evitar que o teste terminasse antes da execução do fluxo reativo.

Esse tipo de abordagem é considerado **uma solução improvisada e pouco elegante**.

Para melhorar isso, adicionamos a biblioteca:

```
Awaitility
```

Ela permite aguardar de forma controlada até que determinada condição seja satisfeita.

---

## Utilizando `AtomicBoolean` no teste

Para utilizar o `Awaitility`, criamos uma variável:

```
AtomicBoolean
```

Inicialmente ela é definida como:

```
false
```

Dentro do `subscribe()`, após recebermos a resposta da API, alteramos o valor para:

```
true
```

Depois utilizamos o `Awaitility` para aguardar até que essa condição seja satisfeita:

```java
await().untilTrue(atomicBoolean);
```

Dessa forma o teste permanece aguardando **até que o fluxo reativo termine**, eliminando a necessidade de utilizar `Thread.sleep()`.

Essa abordagem é:

* mais **limpa**
* mais **segura**
* mais **apropriada para testes assíncronos**

---

## Recapitulando a implementação

Nesta aula aprendemos três conceitos importantes.

### 1. Converter JSON para `Map`

Utilizando:

```java
bodyToFlux(Map.class)
```

o `WebClient` converte automaticamente cada objeto JSON para um `Map`.

---

### 2. Extrair constantes para evitar duplicação

O endpoint foi extraído para a constante:

```
BEER_PATH
```

melhorando a **manutenção e reutilização do código**.

---

### 3. Utilizar `Awaitility` em testes reativos

Substituímos o uso de `Thread.sleep()` por:

```java
await().untilTrue(atomicBoolean);
```

permitindo aguardar corretamente a conclusão do fluxo assíncrono.