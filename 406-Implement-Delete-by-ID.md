Nesta aula, implementamos a operação de exclusão.

### Funcionamento do teste

O teste:

* Espera uma requisição `DELETE`
* Verifica se o ID foi enviado corretamente
* Valida que a operação foi executada

### Implementação

A implementação é simples:

1. Criar instância de `RestClient`
2. Executar `DELETE` com o `beerId`
3. Chamar `retrieve()`

### Observações

* A operação é muito similar ao `PUT`
* A única diferença relevante é o método HTTP (`DELETE`)
* O uso de `toBodilessEntity()` também não é necessárioNesta aula, implementamos a operação de exclusão.

### Funcionamento do teste

O teste:

* Espera uma requisição `DELETE`
* Verifica se o ID foi enviado corretamente
* Valida que a operação foi executada

### Implementação

A implementação é simples:

1. Criar instância de `RestClient`
2. Executar `DELETE` com o `beerId`
3. Chamar `retrieve()`

### Observações

* A operação é muito similar ao `PUT`
* A única diferença relevante é o método HTTP (`DELETE`)
* O uso de `toBodilessEntity()` também não é necessário