Nesta aula, adicionamos o serviço `gateway`.

### Conceito de mapeamento de portas

```yaml
ports:
  - '8080:8080'
```

* Primeiro valor: porta do host
* Segundo valor: porta do container

### Arquitetura final

```mermaid
graph TD
    Gateway --> AuthServer
    Gateway --> RestMVC
    Gateway --> Reactive
    Gateway --> ReactiveMongo
    RestMVC --> MySQL
    ReactiveMongo --> Mongo
```

### Explicação didática

* Todos os serviços rodam dentro da rede Docker
* Apenas o `gateway` expõe porta para o host
* O gateway centraliza o acesso (API Gateway)

Fluxo:

1. Cliente → Gateway
2. Gateway → Serviços internos
3. Serviços → Banco de dados

### Testes realizados

* Geração de token via Auth Server
* Acesso aos endpoints:
  * `/v1` → RestMVC
  * `/v2` → Reactive
  * `/v3` → Reactive Mongo