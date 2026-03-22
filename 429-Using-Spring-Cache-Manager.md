Para resolver o problema de eviction, foi utilizado o `CacheManager`.

Ao invés de depender de anotações, o controle do cache passa a ser manual.

### Estratégia adotada

* Injetar `CacheManager`
* Manipular cache diretamente

Exemplo conceitual:

* `cacheManager.getCache("beerCache").evict(beerId)`
* `cacheManager.getCache("beerListCache").clear()`

### Funcionamento

```mermaid
flowchart TD
    A[Operação de escrita] --> B[Chama clearCache]
    B --> C[Remove item do beerCache]
    B --> D[Limpa beerListCache]
    C --> E[Cache atualizado]
    D --> E
```

### Regras aplicadas

* `saveNewBeer`:
  * Limpa apenas `beerListCache`
* `update`, `delete`, `patch`:
  * Remove item específico do `beerCache`
  * Limpa `beerListCache`

### Método centralizado

Foi criado um método auxiliar `clearCache(UUID beerId)` para evitar duplicação de código.

### Vantagens dessa abordagem

* Resolve limitações do AOP
* Evita refatoração extensa em múltiplas classes
* Garante consistência dos dados

---

## Considerações sobre versões

Não há divergências relevantes entre a implementação do instrutor e as versões atuais:

* `spring-boot-starter-cache` continua válido no Spring Boot 4
* `@EnableCaching` permanece como forma padrão de habilitação
* `CacheManager` continua sendo a abordagem recomendada para controle manual