### Conceito

**MapStruct** é uma ferramenta de conversão entre objetos.

* Usa **Annotation Processing**
* Gera código automaticamente
* Evita código boilerplate

### Objetivo

Criar mappers para conversão:

* `BeerOrder` ↔ DTO
* `BeerOrderLine` ↔ DTO
* `BeerOrderShipment` ↔ DTO

### Explicação

Você define uma interface com `@Mapper`, e o MapStruct:

* Gera a implementação automaticamente
* Converte objetos quando nomes e tipos coincidem

Isso melhora:

* Performance
* Legibilidade
* Manutenibilidade

