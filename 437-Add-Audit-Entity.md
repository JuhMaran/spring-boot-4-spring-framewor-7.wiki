Criamos a entidade `BeerAudit` para persistência dos eventos.

### Objetivo

Armazenar um **snapshot da entidade `Beer` no momento da operação**

### Características

* Estrutura semelhante à entidade `Beer`
* Menos restrições (maior flexibilidade)
* Não utiliza controle de versão do Hibernate

### Campos adicionais

* `createdDateAudit`: data do registro de auditoria
* `principalName`: usuário que realizou a ação
* `auditEventType`: tipo do evento (ex: CREATE, UPDATE)

### Estratégia

* Copiar dados da entidade original
* Persistir como registro histórico

### Observação

* Em ambiente H2: tabela criada automaticamente
* MySQL será tratado posteriormente
