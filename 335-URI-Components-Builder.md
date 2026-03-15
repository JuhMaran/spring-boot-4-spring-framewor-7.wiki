## 335. URI Components Builder

Nesta aula vamos implementar uma funcionalidade muito comum ao consumir APIs REST: **buscar um recurso específico utilizando seu identificador (ID)**.  
Para isso, utilizaremos o **URI Components Builder** do `WebClient`, que permite construir URLs dinamicamente, incluindo **path variables**.

## O problema: não conhecemos o ID previamente

No cenário apresentado, queremos implementar um método que busque uma cerveja específica através do seu ID.  
O problema é que **não sabemos previamente qual é o ID da cerveja**.

Isso ocorre porque:  
* os IDs são gerados automaticamente pelo banco de dados
* sempre que reiniciamos a aplicação, novos dados podem ser inseridos
* consequentemente, os IDs podem mudar

Portanto, não podemos simplesmente escrever um teste com um ID fixo.

## Estratégia utilizada no teste

Para resolver esse problema, o teste executa duas etapas:

1. Primeiro, chama o método que retorna **a lista de cervejas**
2. Em seguida, para cada elemento retornado, chama o método que busca **a cerveja pelo ID**

Esse fluxo utiliza o operador reativo:

```java
flatMap()
```

O método `flatMap()` é utilizado porque estamos transformando um elemento do fluxo (`BeerDTO`) em **um novo publisher reativo** (`Mono<BeerDTO>`).  
Ou seja:

* `listBeerDtos()` retorna um `Flux<BeerDTO>`
* `getBeerById()` retorna um `Mono<BeerDTO>`

O `flatMap()` combina esses publishers dentro do pipeline reativo.

## Criando o método `getBeerById`

Agora precisamos implementar o método responsável por buscar uma cerveja pelo ID.  
Esse método retorna:

```java
Mono<BeerDTO>
```

Utilizamos `Mono` porque estamos esperando **apenas um único resultado**.  
Diferente de `Flux`, que representa múltiplos elementos, `Mono` representa:

* zero ou um elemento.

## Construindo a URL dinamicamente

Para construir a URL com o ID da cerveja utilizamos o **URI Builder do `WebClient`**.  
Nesse caso, o método `uri()` recebe uma função que recebe um `uriBuilder`.  
Com esse objeto podemos montar a URL de forma dinâmica.  
Primeiro definimos o **path com uma variável de caminho**:  

```java
/api/v3/beer/{beerId}
```

Essa variável (`{beerId}`) será substituída pelo valor real do ID durante a execução.  

## Realizando o binding do Path Variable

Após definir o path com `{beerId}`, utilizamos o método:

```java
build(id)
```

Esse método realiza o **binding automático da variável de caminho**.  
Ou seja:

* `{beerId}` será substituído pelo valor de `id`
* o `WebClient` monta a URL final automaticamente

Exemplo de URL resultante:

```
http://localhost:8080/api/v3/beer/69b5ff13a2b4a2bd13181c4d
```

## Convertendo a resposta para um objeto Java

Após construir a requisição HTTP, utilizamos: 

```java
retrieve()
```

para obter a resposta da API.  
Em seguida utilizamos:

```java
bodyToMono(BeerDTO.class)
```

Isso informa ao Spring que:

* o payload JSON deve ser desserializado
* o Jackson deve converter o JSON para um objeto `BeerDTO`
* o resultado será entregue dentro de um `Mono`

## Fluxo completo do teste

No teste implementado, o fluxo ocorre da seguinte maneira:

1. `listBeerDtos()` busca a lista de cervejas
2. Cada objeto `BeerDTO` é processado pelo `flatMap()`
3. O `flatMap()` chama `getBeerById(dto.getId())`
4. O método realiza uma nova requisição HTTP utilizando o ID
5. A resposta é convertida novamente para `BeerDTO`
6. O resultado é exibido no console

A saída esperada no console será algo semelhante a:

```
Crank
Sunshine City
Galaxy Cat
```

Esse resultado confirma que:

* o `WebClient` conseguiu construir corretamente a URL
* o path variable foi substituído corretamente
* a API retornou os dados esperados
* o JSON foi desserializado corretamente para `BeerDTO`

## Pontos importantes da implementação

Alguns conceitos importantes foram introduzidos nesta aula:

### Uso de `Mono`

```java
Mono<BeerDTO>
```

Representa uma operação reativa que retorna **um único resultado**.

### Uso de `flatMap()`

Permite transformar elementos de um `Flux` em **novos publishers reativos**, combinando os fluxos de forma assíncrona.

### Uso do URI Builder

O `uriBuilder` facilita a construção de URLs dinâmicas e evita problemas comuns como:

* concatenação manual de strings
* erros de encoding
* substituição incorreta de parâmetros

## Conclusão da aula

Nesta aula implementamos a funcionalidade de **buscar um recurso específico pelo ID utilizando `WebClient`**.

Os principais pontos abordados foram:

* criação do método `getBeerById`
* uso de `Mono` para representar um único resultado
* construção dinâmica de URLs com `uriBuilder`
* utilização de **path variables**
* composição de publishers reativos utilizando `flatMap()`

Com isso, concluímos a implementação do endpoint **Get By ID** utilizando **Spring WebClient no modelo reativo**.



















