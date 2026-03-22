Nesta aula, configuramos cache em nível de método.

O primeiro passo é definir os caches no arquivo `application.properties`. Um cache pode ser entendido como um mapa em memória.

Exemplo:

* `beerCache` para armazenar objetos Beer

Em seguida, aplicamos a anotação `@Cacheable` no método `getBeerById()`.

Essa anotação indica que:

* O resultado do método será armazenado em cache
* Chamadas futuras com o mesmo parâmetro retornarão o valor do cache

O atributo `key = "#id"` utiliza Spring Expression Language (SpEL) para definir explicitamente a chave do cache.

Mesmo sendo opcional (pois há apenas um parâmetro), isso demonstra como controlar a geração de chaves.

### Funcionamento interno

Quando uma requisição é feita:

```mermaid
sequenceDiagram
    participant Client
    participant Controller
    participant Service
    participant Cache
    participant Database

    Client->>Controller: GET /beer/{id}
    Controller->>Service: getBeerById(id)
    Service->>Cache: Verifica cache

    alt Cache HIT
        Cache-->>Service: Retorna valor
    else Cache MISS
        Service->>Database: Consulta dados
        Database-->>Service: Retorna dados
        Service->>Cache: Armazena resultado
    end

    Service-->>Controller: Retorno
    Controller-->>Client: Resposta
```

### Observações importantes

* Na primeira chamada:
  * O método é executado
  * O banco de dados é acessado
* Nas chamadas seguintes:
  * O método não é executado
  * O valor é retornado diretamente do cache
* O tempo de resposta é reduzido significativamente

O Spring utiliza AOP (Aspect-Oriented Programming) para interceptar chamadas e aplicar o comportamento de cache.
