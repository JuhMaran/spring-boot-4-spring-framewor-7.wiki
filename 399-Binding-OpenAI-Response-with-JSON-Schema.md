Nesta aula, utilizamos o `BeanOutputParser` (atual: `BeanOutputConverter`) do Spring AI.

### Problema anterior

* Parsing manual com Jackson
* Código mais verboso
* Maior chance de erro

### Solução com `BeanOutputConverter`

O Spring AI:

1. Gera automaticamente um JSON Schema
2. Envia esse schema no prompt
3. Garante que o modelo responda conforme o formato
4. Faz o *binding* direto para um `record`

### Funcionamento

* `converter.getFormat()` → gera o schema
* O schema é enviado no prompt
* O modelo responde conforme o schema
* `converter.convert(...)` → transforma em objeto Java

### Benefícios

* Código mais limpo
* Menos parsing manual
* Maior confiabilidade

### Exemplo de instrução gerada

O modelo recebe instruções como:

* Responder em JSON
* Não incluir explicações
* Seguir rigorosamente o schema