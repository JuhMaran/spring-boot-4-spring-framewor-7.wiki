O Logbook também pode ser utilizado em clientes HTTP.

### Explicação Didática

Aqui o objetivo é interceptar requisições feitas pelo cliente.

### Configuração

* Adicionar dependência `logbook-spring`
* Configurar interceptor no `RestTemplateBuilder`

Exemplo conceitual:

```java
ClientHttpRequestInterceptor
```

### Funcionamento

O interceptor:

* Intercepta requisições
* Registra request e response

### Resultado

Logs exibem:

* Método HTTP
* URL
* Headers
* Tempo de execuçã
* Corpo da resposta

### Importância

Muito útil para:

* Debug de integrações externas
* Testes
* Verificação de comportamento do client