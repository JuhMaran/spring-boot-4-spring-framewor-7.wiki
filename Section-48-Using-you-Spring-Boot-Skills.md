440. [Introduction](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/440-Introduction)
441. [Your Assignment - Add Order Functionality](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/441-Add-Order-Functionality)
442. [Create DTOs](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/442-Create-DTOs)
443. [Create MapStruct Mappers](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/443-Create-MapStruct-Mappers)
444. [Add Validation](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/444-Add-Validation)
445. [Initialize Order Data](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/445-Initialize-Order-Data)
446. [TDD - Get Operations](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/446-TDD-%E2%80%90-Get-Operations)
447. [Implement Get Operations](url)
448. [Add Create Order DTO](url)
449. [TDD - Get Operations](url)

## 450. Implement Create Operations

## 451. Add Order Update DTO

### Diferença do CREATE

* Permite atualização parcial
* Pode incluir shipment

### Regras

* `customerId` obrigatório
* `BeerOrderLine`:

  * Sem ID → nova linha
  * Com ID → atualização

### Explicação

Design flexível:

* Permite evolução do pedido
* Facilita uso da API
## 452. TDD - Update Operations

### Objetivo

Testar atualização de pedido

### Verificações

* Alteração de `customerRef`
* Persistência correta

## 453. Implement Update Operations

### Complexidade

* Atualizar pedido
* Criar/atualizar linhas
* Criar/atualizar shipment

### Problemas comuns

* Lazy loading → resolver com `@Transactional`
* Serialização → construtores (`@AllArgsConstructor`, `@NoArgsConstructor`)

### 454. TDD - Delete Operations

### Objetivo

Testar exclusão

### Verificações

* Entidade removida
* Retorno `404` ao tentar acessar novamente

## 455. Implement Delete Operations

### Comportamento

* Sucesso → `204 No Content`
* Não encontrado → `404`

### Explicação

* Uso de `existsById`
* Lançamento de exceção

## 456. Fix Failing Tests

_Corrigir Testes com Falha_

### Problema

Erro de integridade referencial

### Soluções

1. Uso de `@Transactional` (rollback)
2. Criar entidades isoladas para teste

### Explicação

Banco impede:

* Exclusão de dados relacionados

Testes devem:

* Isolar dados
* Evitar efeitos colaterais