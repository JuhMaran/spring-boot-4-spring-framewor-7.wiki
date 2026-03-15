## 338. HTTP PUT com WebClient

Nesta aula, vamos implementar a funcionalidade de **atualização (update)** utilizando o **WebClient**.

No exemplo apresentado, há um **teste automatizado** exibido na tela. O objetivo do teste é **recuperar um objeto `BeerDTO` existente no banco de dados**, alterar o valor do campo `beerName` para `"New Name"` e persistir essa alteração utilizando uma requisição **HTTP PUT**.

### Implementação do método de atualização

Primeiramente, iniciamos a implementação do método responsável pela atualização. O método receberá como parâmetro um objeto `BeerDTO`, que representa a entidade que será atualizada.

Assim como nas operações anteriores, começamos utilizando o **`WebClient`**. Porém, desta vez utilizaremos o método **`put()`**, pois estamos realizando uma **atualização de um recurso existente**.

A URI da requisição é construída utilizando o **`uriBuilder`**, apontando para o endpoint que contém o **identificador do recurso** (`{beerId}`).

Em seguida:

* O **corpo da requisição** é definido com o objeto `BeerDTO` recebido como parâmetro.
* Esse objeto é encapsulado em um **`Mono`**, pois estamos trabalhando com programação reativa utilizando **Project Reactor**.
* Após isso, utilizamos o método `retrieve()` para executar a chamada HTTP.

No entanto, a API foi projetada para retornar **uma resposta sem corpo (bodiless response)** quando ocorre uma atualização. Portanto, utilizamos o método:

```java
toBodilessEntity()
```

Esse método retorna um `ResponseEntity<Void>`, ou seja, apenas os **metadados da resposta HTTP**, sem conteúdo no corpo.

### Recuperando o recurso atualizado

Como o endpoint de atualização retorna **HTTP 204 (No Content)**, não recebemos o objeto atualizado diretamente na resposta.

Por esse motivo, é necessário realizar uma **segunda chamada HTTP**, desta vez utilizando **GET**, para recuperar o recurso atualizado no banco de dados.

Para isso utilizamos:

```java
flatMap(...)
```

O operador `flatMap` permite **encadear operações reativas**, possibilitando que, após a conclusão da requisição `PUT`, seja executada a chamada `getBeerById()`.

A sequência de execução fica da seguinte forma:

1. Enviar uma requisição **HTTP PUT** para atualizar o recurso.
2. Receber uma resposta **sem corpo (204 No Content)**.
3. Executar uma nova requisição **HTTP GET** utilizando `getBeerById()`.
4. Retornar o objeto `BeerDTO` atualizado.

Isso atende ao requisito do teste, que espera receber o **objeto atualizado como retorno do método**.

### Execução do teste

Ao executar o teste, podemos observar no console que o valor do campo `beerName` foi atualizado para `"New Name"`.

O fluxo ocorrido foi:

1. O cliente recupera um objeto `BeerDTO` existente.
2. O campo `beerName` é alterado para `"New Name"`.
3. O método `updateBeer()` envia uma requisição **HTTP PUT** para o servidor.
4. O banco de dados é atualizado (MongoDB).
5. Em seguida, o cliente executa uma nova requisição **HTTP GET**.
6. O objeto atualizado é retornado.

No log de execução podemos observar claramente esse fluxo:

* Primeira requisição:

```
HTTP PUT "/api/v3/beer/{beerId}"
```

Resposta do servidor:

```
204 NO_CONTENT
```

Em seguida, ocorre uma nova requisição:

```
HTTP GET "/api/v3/beer/{beerId}"
```

Resposta do servidor:

```
200 OK
```

O objeto retornado confirma que o valor foi realmente atualizado no banco de dados:

```java
BeerDTO(...,beerName=New Name, ...)
```

Isso demonstra que o **`WebClient`** realizou corretamente a atualização do recurso e que o valor persistido no **MongoDB** foi modificado com sucesso.

---

### Observação sobre a implementação nas versões mais recentes

Na implementação atual utilizando:

* **Spring Framework 7**
* **Spring Boot 4**
* **Spring Reactive Web (WebFlux) 4**
* **Java 25 LTS**

o comportamento do `WebClient` permanece conceitualmente o mesmo.

A principal diferença no projeto apresentado está na **configuração do `WebClient`**:

No curso original, o instrutor utiliza **`WebClientCustomizer`** para configurar o `baseUrl`.

Na implementação atual, foi adotada uma abordagem mais simples:

```java
@Bean
WebClient.Builder webClientBuilder() {
  return WebClient.builder();
}
```

E o `baseUrl` é definido diretamente na criação do cliente:

```java
this.webClient = builder
  .baseUrl("http://localhost:8080")
  .build();
```

Essa abordagem continua sendo totalmente compatível com **Spring Boot 4** e **WebFlux 4**, mantendo o comportamento esperado do `WebClient`.