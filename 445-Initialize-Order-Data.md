### Objetivo

Criar dados iniciais para testes.

### Estratégia

* Usar `CommandLineRunner`
* Criar:
  * 3 clientes
  * 2 pedidos por cliente
  * 2 cervejas por pedido

### Problemas abordados

1. **Persistência incompleta**
   * Resolver com `cascade`
2. **Relacionamento bidirecional**
   * Garantir associação entre `BeerOrder` e `BeerOrderLine`
3. **Dados duplicados**
   * Verificar `count()` antes de inserir

### Explicação

Essa etapa garante:

* Base de dados consistente
* Facilidade para testes
* Evita erros de integridade