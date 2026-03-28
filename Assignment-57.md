## Assignment 57: Process Drink Prepared Event Message from Kafka

[🇺🇸 English Version]

*Receive the Drink Prepared Event message and update the order detail line*

### Assignment instructions

* Create consumer for Drink Prepared
* Create a Spring Data JPA Repository for BeerOrderLine
* Create Kafka Listener to Receive Drink Prepared Event
* Upon receipt of event, update BeerOrderLine status to complete

### **Questions for this assignment**

**Why are we adding a BeerOrderLine Repository?**

* **Answer:** It provides a more direct and efficient way to persist updates at the order line level, reducing the need to load and manipulate the entire aggregate when only a specific entity needs to be modified.
* **Instructor Example:** Many for convenience. We could get the order object, find the line and update it. Easier to update by the order line itself.

---

[🇧🇷 Versão em Português]

### Instruções da atividade

Nesta atividade, você deverá receber a mensagem `DrinkPreparedEvent` e atualizar a linha de detalhe do pedido.

* Criar um consumer para `DrinkPrepared`
* Criar um repositório Spring Data JPA para `BeerOrderLine`
* Criar um Kafka Listener para receber `DrinkPreparedEvent`
* Ao receber o evento, atualizar o status de `BeerOrderLine` para concluído

### Perguntas desta atividade

**Por que estamos adicionando um repositório para `BeerOrderLine`?**

* **Resposta:** Ele permite atualizar diretamente a entidade da linha do pedido de forma mais eficiente, evitando a necessidade de carregar e manipular todo o agregado apenas para modificar um elemento específico.
* **Instrutor:** Principalmente por conveniência. Poderíamos recuperar o pedido completo, localizar a linha e atualizá-la, porém é mais simples atualizar diretamente a linha do pedido.