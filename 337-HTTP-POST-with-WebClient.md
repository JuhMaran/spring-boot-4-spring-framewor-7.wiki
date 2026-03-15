## 337. HTTP POST with WebClient

Nesta aula vamos implementar uma operação **HTTP POST utilizando `WebClient`** para criar um novo recurso na API.

O objetivo é **testar a criação de um novo objeto `BeerDTO`** através do cliente HTTP.

## Objetivo do teste

O teste desta aula executa as seguintes etapas:

1. Criar um novo objeto `BeerDTO`.
2. Enviar esse objeto para a API através de uma requisição **POST**.
3. Receber a resposta da API.
4. Utilizar o **ID do recurso criado** para fazer uma nova chamada à API.
5. Retornar o objeto persistido para o teste.

Essa implementação possui um detalhe importante: **a API não retorna o objeto criado diretamente**.

Em vez disso, ela retorna apenas o **header `Location`**, que contém a URL do recurso recém-criado.

Portanto, precisamos:

* executar o `POST`
* extrair o `Location`
* obter o **ID do recurso**
* chamar novamente a API utilizando `getBeerById()`

## Criando o método `createBeer`

Para isso criamos um novo método no cliente:

```java
createBeer(BeerDTO beerDTO)
```

Esse método retorna:

```java
Mono<BeerDTO>
```

Utilizamos `Mono` porque esperamos **apenas um objeto como resultado**.

## Enviando a requisição POST

Diferente das chamadas anteriores (`GET`), agora utilizamos:

```java
webClient.post()
```

O endpoint utilizado é:

```text
/api/v3/beer
```

Esse endpoint é responsável por **criar um novo recurso na API**.

## Enviando o payload da requisição

Uma etapa essencial em requisições **POST** é enviar o corpo da requisição contendo os dados do objeto.

No `WebClient` isso é feito com:

```java
body(Mono.just(beerDTO),BeerDTO.class)
```

Aqui ocorre o seguinte:

* `Mono.just(beerDTO)` cria um publisher reativo contendo o objeto
* `BeerDTO.class` informa o tipo do payload
* o `WebClient` serializa automaticamente o objeto para **JSON** utilizando o Jackson

Esse JSON será enviado no corpo da requisição HTTP.

## Obtendo a resposta da API

Após enviar a requisição utilizamos:

```java
retrieve()
```

Contudo, neste caso a API **não retorna um body JSON**.

Ela retorna apenas:

* status HTTP
* headers da resposta

Por esse motivo utilizamos:

```java
toBodilessEntity()
```

Esse método retorna um:

```java
ResponseEntity<Void>
```

Ou seja, uma resposta HTTP **sem body**, mas contendo **headers e status code**.

## Extraindo o header `Location`

Após receber a resposta, precisamos acessar o header `Location`.

Esse header contém algo semelhante a:

```text
http://localhost:8080/api/v3/beer/69b6b4709a6fbddf9e40e962
```

Ou seja, a URL do recurso recém-criado.

Para acessar esse valor utilizamos:

```java
getHeaders().

get("Location")
```

Esse método retorna uma **lista de valores**, pois tecnicamente um header pode ter múltiplos valores.

Como nesse caso existe apenas um valor, utilizamos:

```java
get(0)
```

para obter o primeiro elemento da lista.

## Extraindo o ID da URL

Agora precisamos extrair apenas o **ID do recurso** da URL retornada.

A URL possui o formato:

```text
/api/v3/beer/{beerId}
```

Para obter apenas o identificador, utilizamos:

```java
split("/")
```

Isso divide a URL em um **array de strings**.

Exemplo:

```text
["", "api", "v3", "beer", "69b6b4709a6fbddf9e40e962"]
```

O ID será **o último elemento do array**.

Para acessá-lo utilizamos:

```java
array[array.length -1]
```

---

## Encadeando operações reativas

Após obter o ID, precisamos chamar novamente a API utilizando:

```java
getBeerById(id)
```

Esse método retorna um novo publisher:

```java
Mono<BeerDTO>
```

Como estamos criando **um novo publisher dentro do pipeline reativo**, precisamos utilizar:

```java
flatMap()
```

O `flatMap()` permite transformar o resultado anterior em **um novo publisher reativo**.

Assim, o fluxo final será:

1. Enviar requisição POST
2. Receber `ResponseEntity<Void>`
3. Extrair o header `Location`
4. Extrair o ID da URL
5. Chamar `getBeerById()`
6. Retornar o `BeerDTO` persistido

## Problema encontrado durante a implementação

Durante a implementação ocorreu um erro no teste.

A resposta da API estava retornando:

```
HTTP 200 OK
```

Porém **o header `Location` não estava presente**.

Após analisar o problema, foi identificado que o erro era simples: **o corpo da requisição não estava sendo enviado**.

O código havia omitido a chamada:

```java
body(Mono.just(beerDTO),BeerDTO.class)
```

Sem esse corpo JSON, a API não tinha dados para criar o recurso corretamente.

Após adicionar o body na requisição, o teste passou a funcionar corretamente.

## Resultado do teste

Após a correção, o teste executa corretamente e imprime no console algo semelhante a:

```text
BeerDTO(id=69b6b4709a6fbddf9e40e962, beerName=Mango Bobs, beerStyle=IPA, ...)
```

Isso confirma que:

* o recurso foi criado com sucesso
* o `Location` foi recebido
* o ID foi extraído corretamente
* a API foi chamada novamente com `getBeerById()`
* o objeto persistido foi retornado ao teste

## Recapitulando os conceitos da aula

Nesta aula aprendemos como realizar **operações HTTP POST utilizando `WebClient`**.

Os principais conceitos foram:

* criação de requisições **POST**
* envio de payload JSON com `body()`
* uso de `toBodilessEntity()` para respostas sem body
* extração de headers HTTP
* obtenção do `Location` header
* manipulação da URL para extrair o ID
* encadeamento de publishers com `flatMap()`

Esse padrão é muito comum em APIs REST que seguem boas práticas HTTP, onde o **POST retorna apenas o `Location` do recurso criado** em vez do objeto completo.