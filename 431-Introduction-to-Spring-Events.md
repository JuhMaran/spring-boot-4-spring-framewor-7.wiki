Nesta aula, abordaremos os **Spring Application Events**.

O Spring Framework possui dois tipos principais de eventos:

### Tipos de Eventos

* **System Events**
  * Eventos definidos pelo próprio Spring Framework
  * Associados ao ciclo de vida da aplicação (startup, shutdown)
  * Podem incluir eventos em nível de sistema operacional
* **Application Events**
  * Definidos pela própria aplicação
  * Permitem comunicação desacoplada entre componentes

---

### Características dos Application Events

* Permitem publicar eventos para:
  * zero, um ou múltiplos subscribers
* Por padrão, são **síncronos** (executam na mesma thread)
* Podem ser configurados como **assíncronos** (thread pool)

---

### Casos de Uso

* Envio de e-mails após conclusão de processos
* Registro em logs de auditoria
* Notificação de mudança de estado para múltiplos consumidores
* Registro de tentativas de login
* Pós-processamento (ex: detecção de fraude)

Exemplo prático:

* Bloquear um usuário após múltiplas tentativas de login em curto período
* Liberar automaticamente após determinado tempo

---

## Observer Pattern

O Spring Events é baseado no **Observer Pattern**, definido no livro clássico:

**Design Patterns: Elements of Reusable Object-Oriented Software**

Autores:

* Erich Gamma
* Richard Helm
* Ralph Johnson
* John Vlissides
  (**Gang of Four - GoF**)

### Conceito

* Existe um **Subject**
* Existem vários **Observers**
* Observers se registram no Subject
* Quando ocorre um evento, o Subject notifica todos os Observers

---

### Representação com Mermaid

```mermaid
classDiagram
    class Subject {
        +registerObserver()
        +removeObserver()
        +notifyObservers()
    }

    class Observer {
        +update()
    }

    class ConcreteSubject {
        -observers : List
        -state
    }

    class ConcreteObserverA {
        +update()
    }

    class ConcreteObserverB {
        +update()
    }

    Subject <|-- ConcreteSubject
    Observer <|-- ConcreteObserverA
    Observer <|-- ConcreteObserverB

    ConcreteSubject --> Observer : notifies
```

---

### Exemplo Conceitual (Estação Meteorológica)

```mermaid
flowchart LR
    WeatherStation --> PhoneDisplay
    WeatherStation --> TVDisplay

    WeatherStation["WeatherStation (Subject)"]
    PhoneDisplay["PhoneDisplay (Observer)"]
    TVDisplay["TVDisplay (Observer)"]
```

* `WeatherStation` mantém o estado (ex: temperatura)
* `PhoneDisplay` e `TVDisplay` são subscribers
* Quando o estado muda, todos são notificados

---

## Application Events no Spring

### Definição de Eventos

* Eventos são definidos como **POJOs (Plain Old Java Objects)**

---

### Publicação de Eventos

* Realizada via:
  * `ApplicationEventPublisher`

---

### Formas de Assinatura (Subscription)

Os eventos podem ser consumidos por:

* Componentes que implementam:
  * `ApplicationEventPublisherAware`
* Componentes que implementam:
  * `ApplicationListener`
* Métodos anotados com:
  * `@EventListener`

---

## Explicação Didática (Visão de Professor)

O uso de **Spring Events** resolve um problema clássico de acoplamento entre componentes.

Sem eventos:

* Um serviço chama diretamente outro serviço
* Forte acoplamento
* Difícil manutenção e evolução

Com eventos:

* Um componente **publica um evento**
* Outros componentes **reagem ao evento**
* Nenhum deles precisa conhecer o outro diretamente

Isso traz:

* **Baixo acoplamento**
* **Alta coesão**
* **Facilidade de extensão**
* **Melhor organização de responsabilidades**

---

### Exemplo Mental

Imagine:

* Um pedido foi criado
* Em vez de chamar diretamente:
  * serviço de e-mail
  * serviço de auditoria
  * serviço de fraude

Você apenas publica um evento:

```
OrderCreatedEvent
```

E então:

* Um listener envia e-mail
* Outro registra auditoria
* Outro faz análise antifraude

Tudo isso de forma independente.

---

## Observação sobre versões (Spring Framework 7 / Spring Boot 4)

* O uso de `@EventListener` continua sendo a abordagem mais recomendada
* Suporte a execução assíncrona permanece via:
  * `@Async`
* Integração com observabilidade (Micrometer / tracing) está mais avançada
* Eventos continuam sendo POJOs simples (sem necessidade de herdar de classes específicas)

---

Este modelo orientado a eventos é amplamente utilizado em arquiteturas modernas, especialmente em sistemas distribuídos e microsserviços.
