Neste projeto, será implementado um sistema baseado no exemplo do café.

### Objetivo

* Simular um sistema de pedidos de bebidas (taproom virtual)
* Utilizar mensageria com **Apache Kafka**
* Utilizar **Spring Kafka**

### Arquitetura

* Um pedido gera um evento (`OrderPlaced`)
* O pedido é dividido em múltiplos (`DrinkOrder`)
* Mensagens são roteadas para serviços específicos
* Cada microservice processa e retorna resultado
* Resultados são agregados

### Fluxo Geral

```mermaid
flowchart LR
    cafe --> orders --> orderSplitter --> drinks

    drinks --> drinksRouter

    drinksRouter --> coldDrinks
    drinksRouter --> hotDrinks

    coldDrinks --> coldDrinksService
    hotDrinks --> hotDrinksService

    coldDrinksService --> preparedDrinks
    hotDrinksService --> preparedDrinks

    preparedDrinks --> orderAggregator --> deliveries
```

### Sequência de Eventos

```mermaid
sequenceDiagram
    actor Actor
    participant RestMVC
    participant Kafka
    participant IceColdProcessor
    participant ColdProcessor
    participant CoolProcessor

    Actor ->> RestMVC: Place Order
    Actor ->> RestMVC: Pay for Order

    RestMVC ->> RestMVC: Event
    RestMVC ->> Kafka: Order Placed

    Kafka -->> RestMVC: Order Placed
    RestMVC ->> Kafka: Drink Order

    RestMVC ->> Kafka: Drink Order Ice Cold
    RestMVC ->> Kafka: Drink Order Cool
    RestMVC ->> Kafka: Drink Order Cold

    Kafka ->> IceColdProcessor: Drink Order Ice Cold
    IceColdProcessor -->> Kafka: Drink Prepared

    Kafka ->> ColdProcessor: Drink Order Cold
    ColdProcessor -->> Kafka: Drink Prepared

    Kafka ->> CoolProcessor: Drink Order Cool
    CoolProcessor -->> Kafka: Drink Prepared

    Kafka -->> RestMVC: Drink Prepared
    Kafka -->> RestMVC: Drink Prepared
    Kafka -->> RestMVC: Drink Prepared
```

### Próximos Passos

* Adicionar pagamento ao `BeerOrder`
* Adicionar status (`NEW`, `COMPLETE`)
* Criar biblioteca de mensagens compartilhada
* Criar evento `OrderPlaced`
* Implementar `Order Splitter`
* Implementar `Router`
* Criar microservices de processamento
* Consumir eventos e atualizar pedidos
