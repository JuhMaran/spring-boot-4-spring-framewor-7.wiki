O Spring fornece suporte nativo para testes de eventos.

### Configuração

Adicionamos:

```java
@RecordApplicationEvents
```

E utilizamos:

```java
ApplicationEvents applicationEvents;
```

### Validação

Podemos verificar se o evento foi publicado:

```java
Assertions.assertEquals(1,
    applicationEvents.stream(BeerCreatedEvent.class).count());
```

### Conceito

* `applicationEvents.stream(...)` filtra eventos por tipo
* Permite validar cenários com múltiplos eventos

### Benefício

Garante programaticamente que:

* O evento foi realmente publicado
* O fluxo de eventos está funcionando corretamente