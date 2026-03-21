Configuração semelhante ao Spring MVC, com uma diferença:

### Diferença principal

Adicionar dependência:

```xml
logbook-spring-boot-webflux-autoconfigure
```

### Explicação Didática

Como o WebFlux é reativo:

* É necessário suporte específico para esse modelo

### Resumo da configuração

* Mesmas dependências do MVC
* Configuração do Logback igual
* Classe de configuração igual
* Ativar log com `trace`

Resultado:

* Logs de request/response funcionando normalmente