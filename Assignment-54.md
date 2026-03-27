## [🇺🇸 English Version]

*Add Payment Amount to Order*

### Assignment instructions

* We need to have a property for payment information added to the Beer Order Entity
* Add a `BigDecimal` property to `BeerOrder` for payment amount (`paymentAmount`)
* Add Flyway migration for database column
* Add `paymentAmount` to `BeerOrderDto`
* Verify tests pass

### **Questions for this assignment**

**Why are we adding Payment Amount to the Beer Order entity?**

* **Answer:** Adding the payment amount enables the system to validate that an order has been paid, serving as a prerequisite for progressing the order through subsequent processing stages and ensuring business flow integrity.
* **Instructor Example:** We are using adding of the payment amount to trigger the work flow of the Microservices

---

## [🇧🇷 Versão em Português]

### Instruções da atividade

* Precisamos adicionar uma propriedade para informações de pagamento na entidade `BeerOrder`
* Adicionar uma propriedade do tipo `BigDecimal` em `BeerOrder` para o valor do pagamento (`paymentAmount`)
* Adicionar uma migration do Flyway para a coluna no banco de dados
* Adicionar `paymentAmount` em `BeerOrderDto`
* Verificar se os testes estão passando

### Perguntas desta atividade

**Por que estamos adicionando o valor de pagamento à entidade `BeerOrder`?**

* **Resposta:** A adição do valor de pagamento permite validar que o pedido foi efetivamente pago, funcionando como um pré-requisito para o avanço do pedido nas etapas de processamento e garantindo a integridade do fluxo de negócio.
* **Instrutor:** Estamos utilizando a adição do valor de pagamento para disparar o fluxo de trabalho dos microservices.