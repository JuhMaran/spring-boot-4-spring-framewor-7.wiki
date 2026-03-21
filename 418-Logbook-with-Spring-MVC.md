Neste exemplo, foi adicionada a configuração básica do Logbook.

### Explicação Didática

A configuração é simples:

1. Adicionar a dependência `logbook-spring-boot-starter`
2. Atualizar dependências Maven
3. Configurar o nível de log:

```properties
logging.level.org.zalando.logbook=trace
```

O starter já fornece configuração automática (auto-configuration).

### Funcionamento

Após executar a aplicação e realizar uma requisição (por exemplo via Postman):

* O Logbook registra:
  * Requisição (request)
  * Resposta (response)

Esses logs incluem:

* Headers
* Corpo (body)
* URL
* Status HTTP

### Destaque importante

Por padrão:

* Dados sensíveis (como tokens) são mascarados automaticamente

Exemplo:

* Token Bearer aparece oculto com `XXXX`

### Observação prática

Os logs são exibidos como JSON, o que facilita:

* Leitura
* Integração com ferramentas externas
* Análise detalhada