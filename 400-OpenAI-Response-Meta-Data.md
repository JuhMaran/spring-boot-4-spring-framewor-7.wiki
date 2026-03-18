Nesta aula, analisamos os metadados retornados pela API utilizando o debugger.

### Informações importantes

#### 1. Estrutura da requisição

* O prompt é enviado como uma *user message*
* Contém:
  * Texto do template
  * JSON Schema (quando aplicável)

#### 2. Rate Limit

* A API possui limites de requisição
* Importante para ambientes de produção

#### 3. Tokens

* Unidade de cobrança dos LLMs
* Exemplo:
  * ~143 tokens por requisição
  * Aproximadamente $10 por milhão de tokens

### Considerações

* Baixo custo em pequena escala
* Pode crescer significativamente em produção

### Conclusão

Os metadados permitem:

* Monitorar custo
* Avaliar uso
* Controlar performance