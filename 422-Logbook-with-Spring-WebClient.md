Configuração para WebClient (modelo reativo).

### Explicação Didática

Semelhante ao RestTemplate, mas usando filtros reativos.

### Configuração

* Adicionar dependência `logbook-spring-webflux`
* Criar `ExchangeFilterFunction`
* Adicionar ao builder do WebClient

### Passo essencial

Ativar logging:

```properties
logging.level.org.zalando.logbook=trace
```

### Funcionamento

O filtro:

* Intercepta requisições
* Registra request/response

Mesmo quando ocorre erro (ex: 500), o log é gerado.

### Conclusão

A configuração é simples:

* Adicionar dependência
* Configurar filtro
* Ativar `trace`

---

## Conclusão Geral da Seção

O Logbook fornece uma solução robusta para:

* Logging completo de HTTP
* Debugging avançado
* Auditoria
* Observabilidade

Principais vantagens:

* Captura request/response completos
* Suporte a JSON estruturado
* Mascaramento de dados sensíveis
* Integração com ferramentas modernas

É uma ferramenta extremamente útil em ambientes reais, especialmente ao trabalhar com APIs REST e integrações entre sistemas.