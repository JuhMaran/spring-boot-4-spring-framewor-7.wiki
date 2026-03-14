## 330. Obter Lista como JSON String

Nesta aula começamos a trabalhar com o **Spring WebClient**.

O **WebClient** é diferente do `RestTemplate`. Enquanto o `RestTemplate` é um cliente tradicional e síncrono para chamadas HTTP, o **WebClient** é um **cliente reativo**, projetado para consumir **serviços RESTful de forma não bloqueante**, utilizando o modelo reativo do **Spring WebFlux**.

Seguindo a mesma organização utilizada anteriormente com `RestTemplate`, criaremos um **cliente dentro de um pacote `client`**. Esse cliente será definido inicialmente como uma **interface**, chamada `BeerClient`.

Essa interface irá declarar alguns métodos que serão implementados posteriormente. O primeiro método que iremos criar será responsável por **retornar uma lista de cervejas**, mas neste momento vamos trabalhar apenas com **Strings**, sem realizar qualquer tipo de mapeamento para objetos Java.

Ou seja, o objetivo inicial é simplesmente **obter o JSON retornado pelo endpoint como texto**.

Neste momento, o projeto **Reactive Mongo** já está em execução e escutando na **porta 8080**. Portanto, durante o desenvolvimento deste cliente iremos consumir especificamente esse serviço.

Antes de continuar, é importante garantir que:

* O **MongoDB esteja em execução**
* O **projeto reativo anterior esteja rodando na porta 8080**

---

## Implementando o cliente

A implementação do cliente será feita através de um **Spring Service**.

Dentro desse serviço precisamos obter uma instância de `WebClient`.

O **Spring Boot já realiza a auto-configuração do `WebClient`**, porém a **boa prática é utilizar o `WebClient.Builder`**. O builder permite configurar o cliente antes de sua criação, tornando a configuração mais flexível.

Por isso, ao invés de injetar diretamente um `WebClient`, utilizamos o **`WebClient.Builder` no construtor**.

Durante a construção do cliente também podemos definir uma **base URL**, que será utilizada como endereço base para todas as requisições realizadas por esse cliente.

No exemplo da aula, configuramos:

* `http://localhost:8080`

Dessa forma, o `WebClient` já ficará inicializado apontando para esse endereço.

---

## Realizando a requisição HTTP

Depois que o `WebClient` está configurado, podemos realizar a chamada ao endpoint.

O uso do `WebClient` é **muito semelhante ao `WebTestClient`**, que já foi apresentado anteriormente no curso. A API de uso é praticamente idêntica.

A chamada segue os seguintes passos conceituais:

1. Iniciar uma requisição com `get()`
2. Definir o endpoint com `uri()`
3. Executar a requisição com `retrieve()`
4. Converter o corpo da resposta com `bodyToFlux()`

O endpoint utilizado é:

```
/api/v3/beer
```

Como já configuramos a **base URL**, esse caminho será **anexado automaticamente** ao endereço base.

Neste momento estamos solicitando que a resposta seja convertida para:

```java
Flux<String>
```

Ou seja:

* **Não estamos utilizando Jackson**
* **Não estamos fazendo deserialização**
* **Não estamos mapeando para DTOs**

Estamos apenas solicitando que o **corpo da resposta seja retornado como String**.

Isso é útil em cenários como:

* Quando ainda **não conhecemos o formato do JSON**
* Quando precisamos apenas **inspecionar rapidamente a resposta**
* Quando queremos realizar **operações simples com o payload**

---

## Criando o teste

Após implementar o cliente, criamos um teste utilizando `@SpringBootTest`.

O objetivo do teste é simples: **executar o método do cliente e verificar se conseguimos obter a resposta do servidor**.

No teste:

1. O `BeerClient` é injetado pelo **Spring Context**
2. Chamamos o método `listBeer()`
3. Utilizamos `subscribe()` para consumir o `Flux`
4. Imprimimos o resultado no console

Como estamos trabalhando com **programação reativa**, o método `subscribe()` inicia o processamento **de forma assíncrona**.

Isso gera um comportamento importante no teste.

---

## Problema encontrado no teste

Ao executar o teste inicialmente, **nenhuma saída apareceu no console**.

O motivo disso é que o **teste estava finalizando antes da execução completa do `subscribe()`**.

Ou seja:

* O fluxo reativo é iniciado
* O teste termina
* O subscriber ainda não terminou de processar a resposta

Isso gera uma exceção semelhante a:

```java
WebClientRequestException: executor not accepting a task
```

Esse erro pode parecer estranho, mas na prática ele indica que **o processamento assíncrono foi interrompido antes de terminar**.

---

## Solução temporária

Para permitir que o fluxo reativo termine sua execução, foi adicionada uma pausa utilizando:

```java
Thread.sleep(1000)
```

Isso faz com que a thread do teste **aguarde um segundo**, permitindo que o `Flux` finalize o processamento da resposta.

Essa solução **não é elegante**, mas funciona temporariamente para este exemplo.

Em aulas posteriores será apresentado um **método mais adequado utilizando utilitários de espera específicos para testes reativos**, como os fornecidos pelo **Project Reactor**.

---

## Resultado obtido

Após adicionar o `Thread.sleep`, o teste passou a imprimir corretamente a resposta retornada pelo endpoint.

O retorno obtido foi um **JSON contendo a lista de cervejas**, por exemplo:

```bash
[
 {"id":"...","beerName":"Sunshine City","beerStyle":"IPA",...},
 {"id":"...","beerName":"Galaxy Cat","beerStyle":"Pale Ale",...},
 {"id":"...","beerName":"Crank","beerStyle":"Pale Ale",...}
]
```

Observe que **todo o JSON foi retornado como uma única String** dentro do `Flux`.

Isso ocorre porque estamos utilizando:

```
bodyToFlux(String.class)
```

---

## Recapitulando a implementação do WebClient

A implementação do cliente segue estes conceitos principais:

1. O serviço recebe `WebClient.Builder` via **injeção de dependência**
2. O `WebClient` é construído utilizando o builder
3. A **base URL** é configurada (`http://localhost:8080`)
4. A requisição é feita com:

   * `get()`
   * `uri()`
   * `retrieve()`
5. O corpo da resposta é convertido com `bodyToFlux(String.class)`

Neste momento estamos apenas **nos familiarizando com o uso básico do `WebClient`**.

Nos próximos passos evoluiremos para:

* **Mapear o JSON para objetos**
* **Trabalhar com DTOs**
* **Explorar melhor os recursos reativos do `WebClient`**

---

## Nota de atualização de versão

No ambiente atualizado (**Spring Boot 4 / Spring Framework 7 / WebFlux 4**), foi necessário declarar explicitamente um **Bean de `WebClient.Builder`** através da classe `WebClientConfig`:

```java
@Bean
WebClient.Builder webClientBuilder() {
    return WebClient.builder();
}
```

Embora versões anteriores do Spring Boot já realizassem a auto-configuração automaticamente, dependendo da configuração do projeto ou do starter utilizado, pode ser necessário **expor explicitamente o builder como Bean** para permitir sua injeção no serviço.
