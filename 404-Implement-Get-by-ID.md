Nesta aula, implementamos a operação de busca por ID.

### Funcionamento do teste

O teste:

* Configura um mock para uma requisição `GET`
* Inicializa um objeto `BeerDTO`
* Configura o mock para retornar esse objeto
* Verifica se o método retorna corretamente o DTO esperado

### Implementação

A implementação é direta:

1. Criamos uma instância de `RestClient`
2. Executamos um `GET`
3. Construímos a URI com o `beerId`
4. Utilizamos `retrieve().body(BeerDTO.class)`

Observações:

* A sintaxe é muito semelhante ao `WebClient`
* O GitHub Copilot pode sugerir métodos incorretos como `bodyToMono()` ou `block()`, que não existem no `RestClient`

### Resultado

O teste passa com sucesso, confirmando que a implementação está correta.

