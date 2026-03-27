
## [🇺🇸 English Version]

*Add Status to Order Line*

### Assignment instructions

* We need to track the status of Beer Order Lines. Add Status to `BeerOrderLine`
* Add Enum `BeerOrderLineStatus` with values `NEW`, `COMPLETE`
* Add `BeerOrderLineStatus` to `BeerOrderLine`

  * Add `JdbcType` of `smallint`
* Add Flyway migration for database column of type `smallint`
* Add status to `BeerOrderLineDto`
* Verify tests pass

### **Questions for this assignment**

**Why are we using Flyway?**

* **Answer:** Flyway is used to version and automate database schema changes, ensuring consistency, traceability, and repeatability across different environments during application deployment.
* **Instructor Example:** Using a schema migration tool is considered a best practice and helps you manage deployments to multiple deployment environments.

---

## [🇧🇷 Versão em Português]

### Instruções da atividade

* Precisamos rastrear o status das linhas de pedido (`BeerOrderLine`). Adicionar status em `BeerOrderLine`
* Criar o Enum `BeerOrderLineStatus` com os valores `NEW`, `COMPLETE`
* Adicionar `BeerOrderLineStatus` em `BeerOrderLine`

  * Definir `JdbcType` como `smallint`
* Adicionar uma migration do Flyway para a coluna no banco de dados do tipo `smallint`
* Adicionar o status em `BeerOrderLineDto`
* Verificar se os testes estão passando

### Perguntas desta atividade

**Por que estamos utilizando o Flyway?**

* **Resposta:** O Flyway é utilizado para versionar e automatizar alterações no schema do banco de dados, garantindo consistência, rastreabilidade e repetibilidade entre diferentes ambientes durante o deploy da aplicação.
* **Instrutor:** O uso de uma ferramenta de migração de schema é considerado uma boa prática e ajuda a gerenciar implantações em múltiplos ambientes.
