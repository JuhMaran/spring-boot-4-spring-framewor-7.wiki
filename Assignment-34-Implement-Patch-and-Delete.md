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
