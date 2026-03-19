Nesta aula, implementamos a operação de atualização.

### Funcionamento do teste

O teste realiza:

* Um `PUT` simulando atualização (retorno `204 No Content`)
* Um `GET` subsequente para recuperar o recurso atualizado
* Validação de que o objeto retornado corresponde ao atualizado

### Implementação

Fluxo da implementação:

1. Executar `PUT` com o DTO atualizado
2. Não há retorno de corpo (apenas status)
3. Executar `getBeerById()` para recuperar o recurso atualizado

Pontos importantes:

* O método `PUT` não retorna o recurso atualizado
* Precisamos buscar novamente usando o ID

### Observação

O uso de `toBodilessEntity()` não é necessário para o funcionamento.