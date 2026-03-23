Por padrão, os eventos são processados de forma **síncrona**, ou seja:

* Na mesma thread da requisição
* Aumentando o tempo de resposta

### Problema

No caso de auditoria:

* Não queremos impactar a performance da API
* O processamento pode ser desacoplado

### Solução: processamento assíncrono

Passos:

1. Habilitar suporte assíncrono:

```java
@EnableAsync
```

2. Criar um `AsyncTaskExecutor` com **Virtual Threads**:

```java
Executors.newVirtualThreadPerTaskExecutor()
```

3. Marcar o listener com:

```java
@Async
```

### Resultado

* O evento passa a ser processado em outra thread
* A requisição principal retorna mais rapidamente

Fluxo:

```mermaid
flowchart LR
    A[Requisição API] --> B[Publica Evento]
    B --> C[Resposta ao cliente]
    B --> D[Thread Assíncrona]
    D --> E[Event Listener]
    E --> F[Processamento de auditoria]
```

### Observação

* Virtual Threads requerem **Java 21+**
* São leves e eficientes em uso de memória
