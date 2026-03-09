# Documentação Técnica

## Programação Reativa com Spring

**Seção:** 26 — Introduction to Reactive Programming with Spring
**Curso:** Spring Boot 4, Spring Framework 7: Beginner to Guru
**Stack Tecnológica de Referência:**

* Java SE 25 LTS
* Spring Framework 7
* Spring Boot 4

# 1. Reactive Manifesto

## 1.1 Visão Geral

O **Reactive Manifesto** define princípios arquiteturais para construção de sistemas distribuídos modernos que sejam:

* Responsivos
* Resilientes
* Elásticos
* Orientados a mensagens

O manifesto foi publicado originalmente em **2013** e pode ser acessado em:

[http://www.reactivemanifesto.org/](http://www.reactivemanifesto.org/)

### Autores

* Jonas Bonér (criador do Akka)
* Dave Farley
* Roland Kuhn
* Martin Thompson

O manifesto descreve características fundamentais de **sistemas reativos**, fornecendo uma visão **holística da arquitetura de sistemas**.

---

# 2. Princípios dos Sistemas Reativos

## 2.1 Responsive (Responsivo)

Um sistema reativo deve responder em tempo adequado.

### Características

* Tempo de resposta rápido
* Comportamento previsível
* Consistência nas respostas

### Benefícios

* Melhoria da usabilidade
* Detecção rápida de falhas
* Maior confiança do usuário
* Facilidade no tratamento de erros

Responsividade é considerada **a base da utilidade e usabilidade de um sistema**.

---

## 2.2 Resilient (Resiliente)

Sistemas resilientes permanecem responsivos **mesmo diante de falhas**.

### Estratégias utilizadas

| Estratégia  | Descrição                                               |
| ----------- | ------------------------------------------------------- |
| Replication | Replicação de componentes para garantir disponibilidade |
| Containment | Isolamento de falhas dentro de componentes              |
| Isolation   | Separação de responsabilidades                          |
| Delegation  | Recuperação delegada a outros componentes               |

### Características

* Falhas são contidas dentro de componentes
* O sistema continua funcionando mesmo com falhas parciais
* Recuperação automática de componentes
* Alta disponibilidade

---

## 2.3 Elastic (Elástico)

Sistemas reativos devem se adaptar a **variações de carga**.

### Comportamento

* Aumento automático de recursos quando a carga cresce
* Redução de recursos quando a demanda diminui

### Benefícios

* Escalabilidade
* Uso eficiente de infraestrutura
* Manutenção de tempo de resposta consistente

A elasticidade permite que sistemas operem eficientemente em **infraestrutura commodity**.

---

## 2.4 Message Driven (Orientado a Mensagens)

Sistemas reativos utilizam **mensageria assíncrona** entre componentes.

### Objetivos

* Baixo acoplamento
* Isolamento de componentes
* Transparência de localização

### Benefícios

* Melhor controle de fluxo
* Gerenciamento de carga
* Maior escalabilidade

### Comunicação Non-blocking

A comunicação não bloqueante permite que componentes utilizem recursos **apenas quando necessário**, reduzindo overhead.

---

# 3. Programação Reativa

## 3.1 Definição

**Programação Reativa** é um paradigma de programação **assíncrono**, orientado ao processamento de **streams de dados**.

Ela é uma técnica utilizada para implementar **sistemas reativos**.

### Diferença Importante

| Conceito             | Escopo                   |
| -------------------- | ------------------------ |
| Reactive Manifesto   | Arquitetura de sistema   |
| Reactive Programming | Técnica de implementação |

---

## 3.2 Citação Acadêmica

Gerad Berry, cientista da computação francês:

> “Programas reativos mantêm interação contínua com seu ambiente, porém a velocidade é determinada pelo ambiente e não pelo programa.”

### Comparação

| Tipo de Programa       | Característica                 |
| ---------------------- | ------------------------------ |
| Programas Interativos  | Operam em seu próprio ritmo    |
| Programas Reativos     | Respondem a estímulos externos |
| Sistemas de Tempo Real | Geralmente reativos            |

---

# 4. Casos de Uso de Programação Reativa

Aplicações reativas são especialmente úteis em cenários com **alto grau de concorrência ou fluxo contínuo de dados**.

### Exemplos

* Chamadas para serviços externos
* Consumidores de mensagens altamente concorrentes
* Sistemas de streaming de dados
* Planilhas reativas
* Abstrações sobre processamento assíncrono

---

# 5. Características da Programação Reativa

## 5.1 Data Streams

Dados são processados como **fluxos contínuos (streams)**.

### Exemplos

* eventos
* mensagens
* dados de sensores
* streams HTTP
* streams de banco de dados

---

## 5.2 Asynchronous Execution

Eventos são processados **assincronamente**.

### Estrutura típica

* Função executada quando um evento é emitido
* Função executada quando ocorre erro
* Função executada quando o fluxo é concluído

---

## 5.3 Non-blocking Processing

Processamento **non-blocking** evita que threads aguardem recursos.

### Blocking

```
Thread → aguarda resposta de IO
```

Exemplos:

* leitura de disco
* chamada de rede
* acesso ao banco de dados

### Non-blocking

```
Processa dados disponíveis
Solicita notificação quando novos dados chegarem
Continua execução
```

---

# 6. Modelos de Concorrência

## 6.1 Servidor Multi-threaded (Modelo Tradicional Java)

Arquitetura comum em aplicações Java tradicionais.

### Fluxo

```
Request
   ↓
Thread Pool
   ↓
Thread Processing
   ↓
Blocking IO
   ↓
Thread Waiting
```

Características:

* grande quantidade de threads
* threads pausam enquanto aguardam IO
* gerenciamento eficiente pela JVM

---

## 6.2 Servidor Baseado em Event Loop (Node.js)

Node.js utiliza **event loop** com execução single-thread.

### Fluxo

```
Request
   ↓
Event Loop
   ↓
Delegação para operações assíncronas
   ↓
Callback
```

Características:

* single-thread
* IO non-blocking
* callbacks ou promises

### Desafios

* CPU-intensive tasks podem bloquear o event loop
* possibilidade de **callback hell**

---

# 7. Blocking em Requisições Web

Uma requisição HTTP típica pode envolver várias operações potencialmente bloqueantes:

```
Request on Port
   ↓
Parse JSON
   ↓
Call Database
   ↓
Call Database
```

Retorno:

```
Call Database
   ↓
Call Database
   ↓
Parse JSON
   ↓
Return Response
```

Operações comuns que podem bloquear threads:

* acesso a banco
* parsing de JSON
* comunicação de rede

---

# 8. Backpressure

**Backpressure** é o mecanismo que permite ao **Subscriber controlar o fluxo de dados** recebido.

### Objetivo

Evitar sobrecarga do consumidor.

### Funcionamento

```
Publisher → envia dados
Subscriber → controla taxa de consumo
```

Benefícios:

* estabilidade do sistema
* controle de fluxo
* prevenção de sobrecarga

---

# 9. Failures as Messages

Em sistemas reativos, falhas não são tratadas da forma tradicional.

### Modelo tradicional

```
throw Exception
```

### Modelo reativo

Exceções são tratadas por **handlers dentro do fluxo**.

Exemplo conceitual:

```
onNext()
onError()
onComplete()
```

Isso evita a interrupção abrupta do processamento do stream.

---

# 10. Performance em Sistemas Reativos

Um conceito importante:

**Reactive ≠ Fast**

### Aplicações CRUD

Aplicações CRUD tradicionais normalmente **não apresentam ganho significativo de performance**.

### Onde Reactive se destaca

* sistemas de streaming
* sistemas de alta concorrência
* pipelines de processamento de eventos
* aplicações com grande volume de IO

### Benefício principal

Melhor **eficiência no uso de recursos computacionais**.

---

# 11. Reactive Streams API

## 11.1 Objetivo

Criar um **padrão para processamento assíncrono de streams com backpressure non-blocking**.

---

## 11.2 Histórico

Reactive Streams foi iniciado em **2013** por engenheiros de:

* Netflix
* Pivotal
* Lightbend
* Red Hat
* Twitter
* Oracle

### Versões

| Versão | Data          |
| ------ | ------------- |
| 1.0.0  | 30 Abril 2015 |
| 1.0.1  | 2017          |

A especificação foi incorporada ao **Java 9** por meio da **JEP-266**.

---

# 12. Interfaces da Reactive Streams API

A API é composta por **quatro interfaces principais**.

---

## 12.1 Publisher<T>

Responsável por publicar eventos.

```
Publisher<T>
```

Permite que **Subscribers se inscrevam** para receber dados.

---

## 12.2 Subscriber<T>

Consome eventos publicados.

Métodos principais:

```
onSubscribe()
onNext()
onError()
onComplete()
```

---

## 12.3 Subscription

Controla a relação entre Publisher e Subscriber.

Métodos:

```
request()
cancel()
```

Também é responsável pelo **backpressure**.

---

## 12.4 Processor<T,R>

Interface híbrida que atua como:

* Subscriber
* Publisher

Permite criar **pipelines de processamento de dados**.

---

# 13. Fluxo de Eventos em Reactive Streams

Fluxo simplificado:

```
Publisher
   ↓ (events)
Subscriber
   ↑ (demand / backpressure)
Subscription
```

Elementos principais:

| Elemento     | Função                     |
| ------------ | -------------------------- |
| Publisher    | Emite eventos              |
| Subscriber   | Consome eventos            |
| Subscription | Controla fluxo             |
| Processor    | Processa e repassa eventos |

---

# 14. Spring MVC vs Spring WebFlux

## 14.1 Spring MVC

Baseado em:

* `spring-webmvc`
* Servlet API
* Servlet Container

### Servidores comuns

* Tomcat
* Jetty

### Característica

Arquitetura **blocking**.

---

## 14.2 Spring WebFlux

Stack reativo introduzido no Spring Framework.

Baseado em:

* `spring-webflux`
* Reactive Streams

### Servidores suportados

* Netty
* Undertow
* Tomcat
* Jetty

### Característica

Arquitetura **non-blocking**.

---

# 15. Tipos Reativos do Spring

Introduzidos no **Spring Framework 5**.

---

## 15.1 Mono

Representa um stream com **0 ou 1 elemento**.

```
Mono<T>
```

Usado para:

* operações únicas
* respostas HTTP simples
* consultas únicas

---

## 15.2 Flux

Representa um stream com **0 ou muitos elementos**.

```
Flux<T>
```

Usado para:

* streams contínuos
* processamento de eventos
* streaming de dados

---

## 15.3 Relação com Reactive Streams

Tanto **Mono** quanto **Flux** implementam a interface:

```
Publisher
```

da especificação **Reactive Streams**.

---

# Conclusão

A programação reativa oferece um modelo poderoso para construir sistemas:

* altamente concorrentes
* escaláveis
* resilientes

Entretanto, ela **não substitui todas as arquiteturas tradicionais**.

Aplicações CRUD simples geralmente continuam sendo melhor atendidas por arquiteturas tradicionais baseadas em **Spring MVC**.

Sistemas com **alto volume de eventos, IO intensivo ou streaming de dados** são os que mais se beneficiam do modelo reativo implementado com **Spring WebFlux**, **Flux** e **Mono**.
