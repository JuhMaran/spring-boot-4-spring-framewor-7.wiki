Agora implementamos a publicação do evento.

### Problema identificado

Os testes existentes chamavam diretamente o controller, sem passar pelo contexto Spring, o que impedia:

* Uso correto do Spring Security
* Obtenção do contexto de autenticação

### Solução

Criar um teste utilizando `MockMvc`, simulando uma requisição real com JWT.

### Implementação

No serviço (`BeerServiceJPA`):

1. Injetamos o `ApplicationEventPublisher`
2. Refatoramos o método `saveNewBeer` para capturar o objeto persistido
3. Obtivemos o `Authentication` via:

```java
SecurityContextHolder.getContext().getAuthentication()
```

4. Publicamos o evento:

```java
applicationEventPublisher.publishEvent(new BeerCreatedEvent(savedBeer, auth));
```

### Resultado

* O evento é publicado no contexto do Spring
* O listener captura o evento corretamente

Importante:

* Por padrão, o processamento é **síncrono**
* Executado na mesma thread da requisição
