### Importância da Validação

Validação garante qualidade dos dados:

> "Garbage in, garbage out"

### Objetivo

Adicionar validação em:

* DTOs
* Entidades

### Exemplos aplicados

* Quantidade mínima (`orderQuantity >= 1`)
* `@NotBlank` para `trackingNumber`

### Explicação

Validação atua como:

* Primeira linha de defesa
* Garantia de consistência dos dados