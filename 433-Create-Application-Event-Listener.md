O próximo passo é criar um **event listener**, responsável por escutar eventos publicados no contexto da aplicação.

Para isso:

* Criamos um pacote `listeners`
* Definimos uma classe anotada com `@Component`, permitindo que seja gerenciada pelo Spring

O método listener:

* Não retorna valor
* Recebe como parâmetro um `BeerCreatedEvent`

Para que o método seja reconhecido como listener, utilizamos a anotação:

```java
@EventListener
```

### Abordagem adotada

O Spring oferece diversas formas de implementar listeners (interfaces, classes abstratas, etc.), mas esta abordagem é preferida porque:

* Torna o código mais **simples e autocontido**
* Evita poluição com múltiplas interfaces
* Facilita a manutenção

Boa prática adotada:

* **Uma classe por evento**
* Responsabilidade única

Fluxo básico:

```mermaid
flowchart LR
    A[Evento publicado] --> B[Spring Context]
    B --> C[Event Listener]
    C --> D[Processamento do evento]
```
