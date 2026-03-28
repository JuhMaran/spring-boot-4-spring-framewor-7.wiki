### Objetivo

Validar envio e recebimento de mensagens.

### Estratégia

- Uso de **Embedded Kafka**
- Criação de *listener* de teste
- Uso de contador de mensagens

### Fluxo

```mermaid
flowchart LR
    Test --> EventListener
    EventListener --> Kafka
    Kafka --> TestListener
```

### Resultado

Teste garante que:

- Mensagem foi enviada
- Mensagem foi consumida