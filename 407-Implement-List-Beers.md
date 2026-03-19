Nesta aula, implementamos a listagem de cervejas.

Existem dois cenários:

1. Sem parâmetros
2. Com parâmetros de consulta (*query params*)

### Método sem parâmetros

Este método apenas delega para o método principal passando `null`:

```java
listBeers(null, null, null, null, null);
```

### Método com parâmetros

Fluxo:

1. Criar `UriComponentsBuilder`
2. Adicionar parâmetros apenas se não forem `null`
3. Executar `GET` com a URI construída
4. Mapear resposta para `BeerDTOPageImpl`

Exemplo de parâmetros suportados:

* `beerName`
* `beerStyle`
* `showInventory`
* `pageNumber`
* `pageSize`

### Observações

* O uso de `queryParam` é semelhante ao `RestTemplate`
* É necessário verificar cada parâmetro manualmente
* O retorno é uma página (`Page<BeerDTO>`)
