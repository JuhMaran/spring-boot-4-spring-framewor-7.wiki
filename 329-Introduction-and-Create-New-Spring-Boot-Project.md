## 329. Introdução e Criação de um Novo Projeto Spring Boot

Temos aqui um código limpo e bem estruturado, o que permite alta produtividade ao trabalhar com o **Spring Framework**. A partir da versão 5 do framework, foi introduzida a **pilha reativa (reactive stack)**, e juntamente com ela surgiu um novo cliente HTTP reativo chamado `WebClient`.

Esse cliente foi uma novidade no **Spring Framework 5**. Ele é um **cliente de API não bloqueante (non-blocking)**, projetado para consumir **APIs RESTful** de forma reativa. Diferentemente das abordagens tradicionais, o `WebClient` permite que as requisições sejam executadas sem bloquear a thread atual, aproveitando melhor os recursos do sistema.

O `WebClient` possui uma **API fluente (fluent API)** muito semelhante ao estilo utilizado em **WebFlux.fn**, porém trata-se de um componente diferente.

Anteriormente no curso utilizamos o `RestTemplate` para consumir APIs REST. No entanto, o `RestTemplate` é construído sobre a **Java Servlet API**, que é baseada em um modelo **bloqueante (blocking)**.

Em contraste, o **Spring `WebClient`** é parte da infraestrutura **reativa**, funcionando de maneira não bloqueante e alinhado com o modelo do **Spring WebFlux**.

### Comparação conceitual

* `RestTemplate`

  * Baseado em **Java Servlet API**
  * Modelo **blocking**
  * Cada requisição ocupa uma thread até sua conclusão

* `WebClient`

  * Parte do **Spring WebFlux**
  * Modelo **non-blocking**
  * Utiliza **reactive streams** e programação reativa
  * Melhor escalabilidade para aplicações com grande volume de I/O

### Objetivo desta seção

Nesta parte do curso, iremos consumir **a mesma API utilizada anteriormente**, porém agora utilizando o **`WebClient`** em vez de `RestTemplate`.

Ou seja:

1. Antes: consumo de APIs com `RestTemplate`
2. Agora: consumo das mesmas APIs utilizando a **API fluente do `WebClient`**

Isso permitirá comparar as duas abordagens e compreender as vantagens do modelo reativo.

### Próximos passos após implementar o WebClient

Após finalizar a implementação do consumo de APIs com `WebClient`, voltaremos a trabalhar com **segurança**.

Anteriormente no curso fizemos o seguinte:

1. Criamos um projeto utilizando **Spring MVC**
2. Configuramos esse projeto como **OAuth Resource Server**
3. Aplicamos **Spring Security** com **OAuth2**

Agora faremos algo semelhante, porém utilizando o **WebFlux**.

Ou seja, veremos como aplicar **Spring Security** e **OAuth2** em dois contextos diferentes:

* Aplicações baseadas em **Spring MVC**
* Aplicações baseadas em **Spring WebFlux**

### Similaridade entre as configurações

A configuração de segurança será bastante semelhante entre os dois modelos. Isso ocorre porque:

* `WebFlux`
* `WebFlux.fn`

Ambos utilizam a **mesma reactive stack**.

A diferença entre eles está apenas na **API utilizada para definir endpoints**, mas **a infraestrutura subjacente é a mesma**.

Isso significa que:

* Os dois frameworks acessam a **mesma infraestrutura reativa**
* A configuração do cliente e da segurança será **quase idêntica**

### Foco inicial desta seção

Antes de abordar segurança, vamos primeiro explorar:

* Como utilizar `WebClient`
* Como consumir APIs REST
* Como trabalhar com **requisições reativas e não bloqueantes**

---

## Criação do Projeto Spring Boot

Neste vídeo, o instrutor inicia criando um **novo projeto Spring Boot** utilizando o **Spring Initializr**.

Configurações principais do projeto:

* **Nome do projeto:** `spring-6-webclient`
* **Build:** Maven
* **Linguagem:** Java
* **Grupo:** domínio reverso do projeto
* **Dependências principais:**

  * `spring-boot-starter-webflux`
  * `lombok`
  * dependências de **teste**

A dependência mais importante neste projeto é:

`spring-boot-starter-webflux`

Ela adiciona suporte ao **Spring WebFlux**, incluindo o `WebClient`.

Como o objetivo deste módulo é explorar especificamente o funcionamento do `WebClient`, o projeto será propositalmente **pequeno e simples**, contendo apenas o necessário para experimentação.

---

## Estrutura inicial do projeto

Após a criação, o projeto gerado contém:

* `spring-boot-starter-webflux`
* `lombok`
* dependências de teste (`spring-boot-starter-test` e `reactor-test`)

Isso já é suficiente para iniciar o desenvolvimento e começar a explorar o uso do **`WebClient`**.

No próximo vídeo, o projeto será utilizado para começar a implementar chamadas HTTP reativas utilizando o **Spring WebClient**.

---

## Observação sobre versões do ambiente

O instrutor utiliza o seguinte ambiente:

* Spring Framework 6
* Spring Boot 3.4.0
* Java 21
* Spring WebFlux 3.4.0

No ambiente atualizado utilizado nesta implementação:

* **Spring Framework 7+**
* **Spring Boot 4.0.3**
* **Java SE 25 LTS**
* **Spring WebFlux 4.0.3**

### Diferenças relevantes

1. **Dependência de testes**

No ambiente atualizado foi utilizado:

`spring-boot-starter-webflux-test`

Em vez da combinação usada pelo instrutor:

* `spring-boot-starter-test`
* `reactor-test`

O `spring-boot-starter-webflux-test` já inclui utilitários específicos para testes reativos com **WebFlux**.

2. **Configuração do Lombok**

Foi adicionada configuração explícita no `maven-compiler-plugin` para garantir o processamento de anotações:

`annotationProcessorPaths` com `lombok`

Isso garante compatibilidade adequada com **Java 25** e **Spring Boot 4**.

3. **Configuração de propriedades**

O ambiente atualizado utiliza **configuração em YAML**, enquanto o instrutor utiliza **Properties**.

---

## Fluxo de aprendizado desta seção

A sequência de aprendizado apresentada no curso segue o seguinte fluxo:

**Spring WebFlux.fn → Spring WebClient → WebFlux Resource Server → WebFlux.fn Resource Server**

Ou seja:

1. Construção de APIs reativas com **WebFlux.fn**
2. Consumo de APIs utilizando **WebClient**
3. Aplicação de **Spring Security + OAuth2** em **WebFlux**
4. Integração de segurança também no modelo **WebFlux.fn**

Esse fluxo ajuda a compreender **tanto o lado servidor quanto o lado cliente dentro da arquitetura reativa do Spring**.
