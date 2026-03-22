Nesta aula, abordamos a invalidação de cache (cache eviction).

Quando há operações que modificam dados, como:

* `update`
* `delete`
* `patch`

é necessário limpar o cache para evitar dados inconsistentes.

Foi utilizada a anotação `@Caching` com múltiplos `@CacheEvict`:

* Remover item específico de `beerCache`
* Limpar completamente `beerListCache`

### Problema encontrado

Mesmo configurando corretamente, o cache não foi invalidado.

Isso ocorre devido ao funcionamento do AOP no Spring:

* O Spring cria proxies para aplicar comportamentos (como cache)
* Quando métodos são chamados dentro da mesma classe:
  * O proxy não é acionado corretamente
  * O `@CacheEvict` é ignorado

### Resultado

* Dados removidos do banco ainda permanecem no cache
* Problema conhecido como **stale cache**