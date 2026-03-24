Nesta aula, a tarefa é criar os **DTOs (Data Transfer Objects)**.

### Conceito

DTOs são usados para comunicação com a camada web, separando:

* Modelo de persistência (Entities)
* Modelo de transporte (DTOs)

### Objetivo

Criar DTOs para:

* `BeerOrder`
* `BeerOrderLine`
* `BeerOrderShipment`

### Diretrizes

* Remover anotações JPA
* Manter apenas dados necessários para transferência
* Evitar relacionamentos bidirecionais

### Explicação

O DTO funciona como um "espelho" da entidade, porém simplificado. Ele evita:

* Exposição desnecessária da entidade
* Acoplamento entre camadas
* Problemas de serialização