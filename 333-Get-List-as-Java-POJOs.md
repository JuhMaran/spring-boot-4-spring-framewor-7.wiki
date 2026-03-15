## Obter Lista como Java POJOs

Nesta aula vamos implementar a **forma mais comum e recomendada de trabalhar com respostas JSON em aplicações Java**: o **mapeamento direto para objetos Java (POJOs)**.

Nas aulas anteriores vimos diferentes formas de consumir o endpoint utilizando `WebClient`:

* retornar o JSON como `String`
* converter para `Map`
* converter para `JsonNode`

Agora iremos utilizar **DTOs (Data Transfer Objects)** para representar os dados retornados pela API.

## Utilizando um DTO para mapear o JSON

O objetivo desta aula é fazer com que o `WebClient` **consuma o endpoint REST e converta automaticamente o JSON retornado para um objeto Java**.

Para isso utilizamos um **POJO (Plain Old Java Object)** chamado:

```java
BeerDTO
```

Esse objeto já foi utilizado anteriormente no curso e possui propriedades que representam os campos do JSON retornado pela API.

Exemplo de propriedades do objeto:

* `id`
* `beerName`
* `beerStyle`
* `upc`
* `quantityOnHand`
* `price`
* `createdDate`
* `lastModifiedDate`

Como os **nomes das propriedades do DTO correspondem aos nomes dos campos no JSON**, o Jackson consegue realizar o **binding automaticamente**, sem necessidade de configurações adicionais.

## Uso de Lombok no DTO

Para simplificar a implementação do DTO, utilizamos **Project Lombok** com anotações como:

```java
@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
```

Essas anotações geram automaticamente:

* getters e setters
* construtores
* `equals()` e `hashCode()`
* `toString()`
* implementação do **Builder Pattern**

Como as propriedades do objeto correspondem diretamente ao JSON, **não é necessário escrever código de mapeamento manual**.

## Corrigindo um erro das implementações anteriores

Durante a implementação desta aula, foi identificado um erro nas versões anteriores do código.

Nas implementações anteriores foi passado um **parâmetro adicional desnecessário para o método `uri()`**.

Esse parâmetro não é necessário quando estamos utilizando apenas um **path fixo**.

Portanto, a forma correta é simplesmente utilizar:

```java
uri(BEER_PATH)
```

Sem passar parâmetros adicionais.

## Implementando o método no cliente

Para suportar o retorno de DTOs, adicionamos um novo método na interface `BeerClient`:

```java
listBeerDtos()
```

Esse método retorna:

```java
Flux<BeerDTO>
```

Como o endpoint retorna **uma lista de cervejas**, utilizamos um **`Flux`**, que representa um fluxo reativo contendo múltiplos elementos.

## Conversão automática com Jackson

Na implementação do método utilizamos:

```java
bodyToFlux(BeerDTO.class)
```

Isso informa ao Spring que o JSON retornado pela API deve ser:

1. recebido pelo `WebClient`
2. desserializado pelo **Jackson**
3. convertido em objetos `BeerDTO`

Ou seja, o Jackson irá:

* ler o payload JSON
* identificar as propriedades
* criar instâncias de `BeerDTO`
* preencher os atributos automaticamente

Cada objeto JSON retornado pela API será convertido em **uma instância de `BeerDTO` dentro do `Flux`**.

## Executando o teste

Para validar a implementação, foi criado um teste que consome o método:

```java
listBeerDtos()
```

No `subscribe()` apenas imprimimos no console:

```java
dto.getBeerName()
```

Ao executar o teste, os nomes das cervejas são exibidos no console:

```
Galaxy Cat
Sunshine City
Crank
```

Isso confirma que:

1. o `WebClient` realizou a chamada HTTP
2. a API retornou o JSON corretamente
3. o Jackson converteu o JSON em objetos `BeerDTO`
4. o `Flux` entregou os objetos ao `subscriber`

## Testes de integração

É importante observar que os testes desta aula **não são testes unitários isolados**.

Eles são **testes de integração funcional**, pois dependem de:

* um **servidor Spring rodando**
* o **endpoint REST disponível**
* o **MongoDB em execução**
* o serviço escutando na **porta 8080**

Ou seja, o teste realmente:

1. faz a chamada HTTP
2. recebe a resposta da API
3. desserializa o JSON

Isso garante que **todo o fluxo da aplicação está funcionando corretamente**.