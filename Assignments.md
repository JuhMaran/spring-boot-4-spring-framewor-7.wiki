## Section 2: Building a Spring Boot Web App

### Assignment 1: Hands on Assignment – Add Publisher Entity

**A anotação `@Entity` é obrigatória?**

**Resposta:** Sim, a anotação `@Entity` é necessária para que o JPA reconheça e mapeie a classe como uma entidade persistente no banco de dados.

### Assignment 2: Hands on Assignment – Display List of Authors

**Na implementação do serviço, por que usar a anotação `@Override`?**

**Resposta:** A anotação `@Override` é utilizada para indicar que um método está implementando ou sobrescrevendo um método declarado em uma interface ou superclasse. Ela melhora a legibilidade do código e permite que o compilador detecte erros caso a assinatura do método não corresponda à definida na interface.

---

## Section 3: Performing Dependency Injection with Spring

### Assignment 3: Create Spring DI Example project

### Assignment 4: Dependency Injection Assignment

---

## Section 33: Spring WebClient

### Assignment 34: Implement Patch and Delete

**Assignment instructions**

- Complete WebClient CRUD endpoints
    - Add PATCH Operation
    - Add Delete Operation
        - Return Void - use `then()`
        - Use `.doOnSuccess()` to set atomic boolean, subscribe won’t work.

**Questions for this assignment**

[**🇺🇸 English Version]**

**Why won't `subscribe` work?**

**Answer:** `subscribe()` will not work in this case because the reactive pipeline returns `Mono<Void>`. Since there is no emitted value, the `subscribe` consumer does not receive any data to process. Instead, lifecycle callbacks such as `doOnSuccess()` must be used to react when the operation completes successfully.

**Instructor:** A void is being returned, thus nothing is passed to `subscribe`.

[🇧🇷 Versão em Português]

Por que `subscribe` não funciona?

**Resposta:** `subscribe()` não funciona nesse caso porque o pipeline reativo retorna um `Mono<Void>`. Como não há valor emitido pelo fluxo reativo, o `subscribe` não recebe nenhum dado para processar. Portanto, é necessário utilizar callbacks do ciclo de vida, como `doOnSuccess()`, para reagir quando a operação for concluída com sucesso.

**Instrutor:** Um `void` está sendo retornado, portanto nada é passado para o `subscribe`.



