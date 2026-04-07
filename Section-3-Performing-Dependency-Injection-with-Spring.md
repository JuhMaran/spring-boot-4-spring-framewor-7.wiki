## 30. Introdução

Criamos com sucesso uma aplicação web com Spring Boot. A partir deste ponto, vamos avançar para **injeção de dependências**. Esse é um dos conceitos fundamentais do Spring e uma ferramenta extremamente poderosa.

A injeção de dependências permite **injetar dependências em tempo de execução**, possibilitando compor o comportamento da aplicação com base no que é injetado. Trata-se de um conceito essencial que deve ser bem compreendido ao trabalhar com o Spring Framework.

Nesta seção, faremos um **aprofundamento (deep dive)** em injeção de dependências. Em seguida, abordaremos **RESTful Web Services** e o **Project Lombok**. Posteriormente, iniciaremos a construção de APIs REST utilizando **Spring MVC**.

### Tecnologias Envolvidas

- Java
- Spring Framework
- Spring Boot
- Spring MVC
- RESTful APIs
- Project Lombok

## 31. Princípios SOLID de POO

Nesta aula, abordaremos os princípios **SOLID** da Programação Orientada a Objetos.

Os princípios SOLID surgiram em março de 1995, propostos por **Robert Martin (Uncle Bob)**. Posteriormente, tornaram-se a base do livro *Agile Software Development: Principles, Patterns, and Practices*. O acrônimo SOLID foi cunhado por **Michael Feathers**.

### Princípios SOLID

- **S** – Single Responsibility Principle (SRP)
- **O** – Open/Closed Principle (OCP)
- **L** – Liskov Substitution Principle (LSP)
- **I** – Interface Segregation Principle (ISP)
- **D** – Dependency Inversion Principle (DIP)

### SRP - Single Responsibility Principle

Só porque você pode, não significa que deve.

- Cada classe deve ter **uma única responsabilidade**
- Deve haver **apenas um motivo para mudança**
- Classes devem ser **pequenas e coesas**
- Evite “God Classes”
- Divida classes grandes em menores
- Métodos muito extensos (ex: 2000 linhas) são inviáveis para testes

### OCP - Open Closed Principle

“Cirurgia aberta não é necessária para vestir um casaco”

- Classes devem ser:
    - **Abertas para extensão**
    - **Fechadas para modificação**
- Permitir extensão sem alterar código existente
- Uso de:
    - Variáveis privadas
    - Getters/Setters quando necessário
    - Classes abstratas

### LSP - Liskov Substitution Principle

“Se parece um pato, grasna como um pato, mas precisa de bateria — abstração errada”

- Proposto por **Barbara Liskov (1998)**
- Objetos devem ser substituíveis por subtipos sem quebrar o sistema
- Teste clássico:
    - Um quadrado **é** um retângulo
    - Um retângulo **não é** um quadrado

### ISP - Interface Segregation Principle

- Interfaces devem ser **específicas**
- Prefira várias interfaces pequenas a uma genérica
- Reduza dependências
- Evite “God Interfaces”
- Componentes devem ser **plug and play**

### DIP - Dependency Inversion Principle

“Você soldaria uma lâmpada direto na parede?”

- Abstrações **não devem depender de detalhes**
- Detalhes devem depender de abstrações
- Objetos de alto e baixo nível dependem da mesma abstração
- Evita acoplamento forte

### Resumo

- Melhora a qualidade do código
- Facilita testes
- Facilita manutenção
- Evita acoplamento forte
- Aplicar com pragmatismo

## 32. O Spring Context

Nesta seção, exploramos o **Spring Context**, responsável por:

- Criar e gerenciar **Spring Beans**
- Realizar **injeção de dependências**

### Funcionamento

- O Spring realiza **component scan**
- Identifica classes anotadas (`@Controller`, etc.)
- Cria instâncias (beans)
- Armazena no **ApplicationContext**

### Exemplo de fluxo

1. Classe anotada com `@Controller`
2. Spring detecta via scan
3. Bean é criado
4. Bean é armazenado no contexto
5. Pode ser recuperado via `getBean()`

## 33. Spring Test Context

O contexto Spring também pode ser utilizado em testes.

### Características

- Uso de `@SpringBootTest`
- Criação automática do contexto
- Injeção com `@Autowired`

### Abordagens

1. Via ApplicationContext:

```java
applicationContext.getBean(MyController.class);
```

1. Via injeção direta:

```java
@Autowired
MyController myController;
```

## 34. Fundamentos de Dependency Injection

### Definição

Dependency Injection (DI) ocorre quando uma dependência é fornecida por outro objeto.

### Analogia

Você declara a necessidade, e o sistema fornece o recurso.

### Tipos de Injeção

- Por propriedade (**não recomendado**)
- Por setter
- Por construtor (**mais recomendado**)

### Classes Concretas vs Interfaces

- Prefira **interfaces**
- Permite:
    - Flexibilidade
    - Substituição de implementações
    - Facilidade para mock em testes

### IoC - Inversion of Control

- Controle invertido para o framework
- Spring decide quais dependências injetar
- Exemplo:
    - H2 vs MySQL

### IoC vs DI

| Conceito | Descrição |
| --- | --- |
| DI | Como dependências são fornecidas |
| IoC | Quem controla o processo |

### Boas Práticas

- Preferir **injeção por construtor**
- Usar `private final`
- Programar para interfaces
- Evitar excesso de DI

### 35. Dependências sem Injeção

Exemplo de implementação sem DI:

```java
this.greetingService = new GreetingServiceImpl();
```

### Problemas

- Alto acoplamento
- Baixa flexibilidade
- Difícil manutenção
- Difícil teste

## 36. Dependency Injection sem Spring

### Tipos implementados manualmente

1. Property Injection
2. Setter Injection
3. Constructor Injection (melhor abordagem)

### Problemas identificados

- `NullPointerException`
- Código mais verboso
- Gerenciamento manual

## 37. Dependency Injection com Spring Framework

### Configuração

- `@Service`
- `@Controller`
- `@Autowired`

### Comportamento

- Spring gerencia instâncias
- Injeta automaticamente dependências
- Usa reflexão quando necessário

### Observação importante

- `@Autowired` em propriedade usa reflexão (menos eficiente)
- Setter injection requer anotação no método

## 38. Primary Beans

Quando há múltiplas implementações:

```java
@Primary
```

### Comportamento

- Define implementação padrão
- Usado quando há ambiguidade

## 39. Uso de Qualifiers

Permite escolher explicitamente o bean:

```java
@Qualifier("nomeDoBean")
```

### Regras

- Nome padrão: nome da classe com inicial minúscula
- Pode customizar nome do bean
- Deve ser usado com `@Autowired`

## 40. Spring Profiles

Permite ativar diferentes configurações:

```java
@Profile("EN")
@Profile("ES")
```

### Uso

- Alternar implementações
- Configurações por ambiente

### CLI (Exemplo de execução com perfil)

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=EN
```

## 41. Default Profile

Perfil especial:

```java
@Profile("default")
```

### Comportamento

- Ativado quando nenhum perfil está definido
- Evita falhas por ausência de beans

## 42. Ciclo de Vida do Bean

### Fluxo

Instantiate → Populate → Aware Interfaces →

PostProcessors → Init → Ready → Destroy

### Etapas principais

- Instanciação
- Injeção de propriedades
- Inicialização
- Uso
- Destruição

### Interfaces de Callback

- `InitializingBean.afterPropertiesSet()`
- `DisposableBean.destroy()`

### Anotações

- `@PostConstruct`
- `@PreDestroy`

### BeanPostProcessor

- Intercepta criação de beans
- Executado para todos os beans

## 43. Demonstração do Ciclo de Vida

Demonstra:

- Execução de callbacks
- Ordem de inicialização
- Processamento global de beans

### Observações

- Alta flexibilidade
- Uso raro (casos avançados)

## Principais Conceitos

### Baixo Acoplamento (Low Coupling)

Refere-se à **redução da dependência entre componentes** de um sistema. Em aplicações bem projetadas, classes conhecem apenas o necessário sobre outras classes, evitando dependências rígidas.

* Facilita manutenção e evolução do sistema
* Permite substituição de implementações sem impacto amplo
* Amplamente promovido pelo uso de **interfaces** e **Dependency Injection**

### Alta Coesão

Indica o quanto uma classe ou módulo possui **responsabilidades bem definidas e relacionadas entre si**.

* Classes coesas fazem **uma única coisa bem feita**
* Reduz complexidade
* Melhora legibilidade e manutenção
* Está diretamente relacionada ao **Single Responsibility Principle (SRP)**

### Abstração

Consiste em **ocultar detalhes de implementação** e expor apenas o necessário.

* Uso de interfaces e classes abstratas
* Permite trocar implementações sem afetar consumidores
* Base para **DIP (Dependency Inversion Principle)**

### Modularização

Divisão do sistema em **módulos independentes e reutilizáveis**.

* Facilita manutenção e escalabilidade
* Permite desenvolvimento paralelo
* Reduz impacto de mudanças

## Spring Core

### ApplicationContext

Interface central do Spring responsável por:

* Gerenciar o ciclo de vida dos **beans**
* Realizar **injeção de dependências**
* Resolver configurações e propriedades

É o **container IoC** do Spring.

### Bean

Objeto gerenciado pelo Spring.

* Criado, configurado e destruído pelo container
* Pode ser definido via:
  * Anotações (`@Component`, `@Service`, etc.)
  * Configuração Java ou XML

### Component Scan

Mecanismo que permite ao Spring **localizar automaticamente classes anotadas**.

* Busca por:
  * `@Component`
  * `@Service`
  * `@Controller`
  * `@Repository`
* Baseado no pacote da classe principal e subpacotes

### Anotações Spring

Utilizadas para configurar o comportamento da aplicação.

Principais exemplos:

* `@Component` → define bean genérico
* `@Service` → camada de serviço
* `@Controller` → camada web
* `@Autowired` → injeta dependência
* `@Qualifier` → especifica implementação
* `@Primary` → define bean padrão

## Testes com Spring

### Test Context

Ambiente de execução de testes com suporte ao Spring.

* Inicializa o **ApplicationContext**
* Permite uso de beans reais em testes

### Injeção Automática

Uso de `@Autowired` para injetar dependências automaticamente.

* Reduz código boilerplate
* Utiliza o contexto do Spring

### Integração com JUnit 5

Spring integra-se com JUnit 5 através de:

* `@SpringBootTest`
* Execução de testes com contexto Spring completo
* Suporte a testes de integração

## Injeção de Dependências e IoC

### Dependency Injection (DI)

Técnica onde dependências são fornecidas externamente.

* Pode ser via:
  * Construtor (preferido)
  * Setter
  * Campo (não recomendado)

### Inversion of Control (IoC)

Princípio onde o controle da criação e gerenciamento de objetos é delegado ao framework.

* Spring controla:
  * Instanciação
  * Configuração
  * Injeção de dependências

### Baixo Acoplamento (Aplicado)

Resultado direto do uso de DI e IoC.

* Componentes independentes
* Facilidade de substituição

### Testabilidade

Capacidade do código ser facilmente testado.

* DI facilita uso de **mocks**
* Interfaces permitem substituição de dependências
* Reduz necessidade de configurações complexas

## Ciclo de Vida dos Beans

### Lifecycle

Define as etapas que um bean percorre dentro do Spring:

1. Instanciação
2. Injeção de dependências
3. Inicialização
4. Uso
5. Destruição

### Callbacks

Métodos executados em pontos específicos do ciclo de vida.

* Interfaces:
  * `InitializingBean`
  * `DisposableBean`
* Anotações:
  * `@PostConstruct`
  * `@PreDestroy`

### Inicialização e Destruição

* Inicialização:
  * Após injeção de dependências
  * Configura estado inicial do bean
* Destruição:
  * Executada ao encerrar o contexto
  * Libera recursos

### Processamento Global de Beans

Realizado por `BeanPostProcessor`.

* Intercepta todos os beans
* Permite:
  * Modificação
  * Customização
  * Aplicação de lógica transversal
* Métodos principais:
  * `postProcessBeforeInitialization`
  * `postProcessAfterInitialization`
