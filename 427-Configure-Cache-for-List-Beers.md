Nesta aula, aplicamos cache ao método de listagem (`listBeers`).

Esse método recebe múltiplos parâmetros opcionais, como:

* `beerName`
* `beerStyle`
* `pageNumber`
* `pageSize`

Foi criado um novo cache:

* `beerListCache`

A anotação `@Cacheable(cacheNames = "beerListCache")` foi aplicada sem definição explícita de chave.

### Geração automática de chave

O Spring automaticamente gera a chave do cache com base em:

* Todos os parâmetros do método

Ou seja, cada combinação de parâmetros gera uma entrada distinta no cache.

### Comportamento

```mermaid
flowchart TD
    A[Requisição listBeers] --> B{Parâmetros iguais?}
    B -->|Sim| C[Cache HIT]
    B -->|Não| D[Executa método]
    D --> E[Consulta banco]
    E --> F[Armazena no cache]
    C --> G[Retorna resposta]
    F --> G
```

### Observações

* Primeira execução: consulta o banco
* Execuções subsequentes com mesmos parâmetros: retorno do cache
* Alteração de parâmetros: nova entrada no cache

Isso melhora significativamente a performance, mas aumenta o número de entradas no cache conforme diferentes combinações são utilizadas.
