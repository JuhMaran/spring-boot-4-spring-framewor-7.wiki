Para evitar código manual, utilizamos **MapStruct**.

### Método criado

```java
BeerAudit beerToBeerAudit(Beer beer);
```

### Comportamento

* Mapeia automaticamente propriedades com mesmo nome
* Ignora campos específicos com `@Mapping(ignore = true)`

### Vantagens

* Redução de código boilerplate
* Atualização automática ao adicionar novos campos

### Funcionamento

* MapStruct usa **annotation processing**
* Gera implementação no momento da compilação