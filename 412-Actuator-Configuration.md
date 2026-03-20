Adicionar o `Spring Boot Actuator` ao projeto é simples:

* Adicionar dependência `spring-boot-starter-actuator`
* Atualizar dependências do Maven
* Iniciar a aplicação

Ao testar `/actuator/health`, inicialmente ocorre erro `401 Unauthorized`, pois o `Spring Security` ainda não está configurado.

### Explicação didática

O instrutor mostra que:

* O Actuator funciona imediatamente após adicionar a dependência
* Porém, a segurança bloqueia o acesso
* É necessário configurar um *Security Filter Chain* específico para liberar os endpoints do Actuator

### Conceito importante

Uso de:

* `EndpointRequest.toAnyEndpoint()`

Esse utilitário permite aplicar regras de segurança especificamente aos endpoints do Actuator.