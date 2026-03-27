Este exemplo ilustra conceitos de mensageria usando uma analogia com uma cafeteria.

### Fluxo do processo

* Cliente faz pedido
* Informa nome
* Realiza pagamento
* Nome é escrito no copo
* Pedido entra em uma fila
* Itens são preparados de forma independente

### Conceitos aplicados

* **Processamento assíncrono**
* **Fila (queue) desacopla componentes**
* **Competing Consumers:** múltiplos processadores
* **Correlation Identifier:** nome no copo
* **Tratamento de erros:**
  * Ignorar
  * Retry
  * Ação compensatória

### Two-Phase Commit

* Abordagem antiga para transações distribuídas
* Complexa e pouco utilizada atualmente

### Exemplo com EIP

* Pedido é dividido (splitter)
* Roteado (router)
* Processado
* Agregado novamente (aggregator)
