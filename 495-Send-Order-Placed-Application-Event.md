### Alterações Realizadas

- Adicionado campo `paymentAmount` em `BeerOrderUpdateDTO`
- Criado evento `OrderPlacedEvent`

### Publicação do Evento

- Uso de `ApplicationEventPublisher`
- Evento publicado ao atualizar valor de pagamento

### Fluxo

```mermaid
sequenceDiagram
    participant Service
    participant SpringEvent
    participant Listener

    Service->>SpringEvent: publishEvent(OrderPlacedEvent)
    SpringEvent->>Listener: entrega evento
```

### Objetivo

Preparar base para integração assíncrona com Kafka.