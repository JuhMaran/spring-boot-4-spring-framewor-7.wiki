## 440. Introduction

Isso conclui a seção do curso sobre **Spring Application Events**. Novamente, trata-se de uma ferramenta muito interessante que existe no Spring há bastante tempo. Muitas pessoas não conhecem bem os eventos de aplicação, mas é um recurso bastante útil do **Spring Framework**.

Voltaremos a utilizar esse recurso futuramente no curso. Quando abordarmos o conteúdo de **Apache Kafka**, utilizaremos eventos de aplicação para enviar mensagens de forma assíncrona.

Nesta seção do curso, iremos focar na aplicação prática das suas habilidades com o **Spring Framework**. O objetivo é desafiá-lo por meio de uma série de atividades, permitindo que você aplique tudo o que foi aprendido até agora.

Essa é uma seção importante, pois reforça o aprendizado ao colocar em prática os conceitos estudados. Após esta etapa, avançaremos para **Docker** e **Kubernetes**, que são fundamentais para o deploy de aplicações Spring. Porém, antes disso, o foco será no desenvolvimento prático com Spring.

**Fluxo do conteúdo:**

* Spring Events → Aplicação de Habilidades com Spring → Docker com Spring Boot → Kubernetes com Spring Boot

## 441. Your Assignment - Add Order Functionality

_Sua Tarefa - Adicionar Funcionalidade de Pedido_

Nesta seção, há uma tarefa significativa: criar endpoints RESTful para a entidade **BeerOrder**.

O objetivo é aplicar os conhecimentos adquiridos ao longo do curso. A prática é essencial para consolidar o aprendizado e garantir retenção de longo prazo.

### Formato da atividade

* Cada aula começa com um objetivo
* Você deve pausar e tentar resolver sozinho
* Depois, pode continuar para ver a implementação

### Abordagem da implementação

O fluxo será semelhante ao já visto no curso:

1. Criar DTOs
2. Criar Mappers
3. Adicionar validação
4. Implementar operações seguindo TDD:
   * GET
   * CREATE
   * UPDATE (PUT e PATCH)
   * DELETE
5. Adicionar auditoria

### Resumo

* **Objetivo**: Criar endpoints RESTful para `BeerOrder`
* **Abordagem**: Aplicar conhecimentos do curso
* **Metodologia**: TDD + prática guiada

## 442. Create DTOs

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

## 443. Create MapStruct Mappers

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

## 444. Add Validation

### Importância da Validação

Validação garante qualidade dos dados:

> "Garbage in, garbage out"

### Objetivo

Adicionar validação em:

* DTOs
* Entidades

### Exemplos aplicados

* Quantidade mínima (`orderQuantity >= 1`)
* `@NotBlank` para `trackingNumber`

### Explicação

Validação atua como:

* Primeira linha de defesa
* Garantia de consistência dos dados

## 445. Initialize Order Data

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

## 446. TDD - Get Operations

### Objetivo

Criar testes antes da implementação (TDD).

### Testes necessários

* Listar pedidos
* Buscar por ID

### Ferramenta

* `Spring MockMvc`

### Boas práticas

* Usar constantes para URLs
* Aplicar princípio **DRY**

### Explicação

TDD garante:  

* Código testável
* Menos bugs
* Melhor design

## 447. Implement Get Operations

### Funcionalidades

* `getById`
* `listBeerOrders` (com paginação)

### Parâmetros

* `pageNumber`
* `pageSize`

### Explicação

* Uso de `PageRequest`
* Retorno de `Page`
* Conversão via mapper

### Observação

Paginação no Spring é baseada em zero:

* Página 0 = primeira página

## 448. Add Create Order DTO

### Problema

DTO padrão não é adequado para criação.

### Solução

Criar DTO específico com:

* `customerId`
* `beerId`

### Explicação

Evita enviar objetos completos:

* Reduz payload
* Evita inconsistência
* Melhora performance

## 449. TDD - Get Operations

### Objetivo

Criar teste para criação de pedido.

### Validação

* Status `201 Created`
* Header `Location`

### Explicação

Esse padrão segue boas práticas REST:

* Indicar recurso criado
* Informar localização

## 450. Implement Create Operations

### Fluxo

1. Receber `BeerOrderCreateDTO`
2. Buscar entidades relacionadas
3. Persistir pedido
4. Retornar `201 + Location`

### Tratamento de erro

* `404 Not Found` para IDs inválidos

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