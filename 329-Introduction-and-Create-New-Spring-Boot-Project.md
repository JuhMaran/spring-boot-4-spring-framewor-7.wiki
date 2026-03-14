## 329. Introdução e Criação de um Novo Projeto Spring Boot

Portanto, trata-se de um código limpo e bem estruturado, permitindo que você seja bastante produtivo ao utilizá-lo.

No **Spring Framework 5**, quando foi introduzida a **reactive stack**, também foi adicionado um cliente reativo chamado **WebClient**. Esse cliente foi uma novidade no **Spring Framework 5**. Trata-se de um **cliente de API não bloqueante (non-blocking)**, que podemos utilizar de forma reativa para consumir **APIs RESTful**.

O **WebClient** possui uma **API fluente (fluent API)** muito semelhante ao **WebFlux.fn**, portanto é completamente diferente das abordagens anteriores.

Anteriormente, no curso, utilizamos o **RestTemplate**. Entretanto, o **RestTemplate** é construído sobre a **Java Servlet API**, que é um **framework bloqueante (blocking)**.

Já o **Spring WebClient** é um **framework não bloqueante**, funcionando de maneira semelhante ao **WebFlux**, porém focado no consumo de APIs.

Neste curso, iremos consumir **a mesma API** que utilizamos anteriormente. No passado, consumimos essas APIs utilizando **RestTemplate**; agora faremos a mesma coisa utilizando os aspectos **fluent** do **Spring WebClient**.

Depois que concluirmos a implementação utilizando **WebClient**, voltaremos ao tema de **segurança**.

Anteriormente, pegamos o projeto **Spring MVC** que configuramos e adicionamos **OAuth Resource Servers** a ele, transformando-o em um **servidor de recursos OAuth**.

Agora queremos fazer o mesmo aqui, mas utilizando **WebFlux**.

Assim, veremos como aplicar **Spring Security** e **OAuth2** não apenas em **Spring MVC**, mas também em **WebFlux** e **WebFlux.fn**.

A configuração será muito semelhante entre os dois, pois lembre-se:

* **WebFlux** e **WebFlux.fn** utilizam a **reactive stack**.
* Eles apenas fornecem **APIs diferentes**, mas **a infraestrutura subjacente é a mesma**.

Ou seja, esses dois frameworks fornecem acesso à **mesma infraestrutura reativa**, apenas com interfaces diferentes.

Quando formos configurar o cliente, a configuração será **quase idêntica**.

Mas antes disso, vamos explorar como utilizar o **Spring WebClient** para consumir APIs de forma **reativa e não bloqueante**.

---

## Criação do Projeto Spring Boot

Neste vídeo, vamos criar um **novo projeto Spring Boot**.

Vou clicar em **Create New Project**.

Novamente utilizarei o **Spring Initializr**.

Desta vez, vou nomear o projeto como:

```
spring6-webclient
```

O **WebClient** é considerado o **substituto do RestTemplate**, sendo a **nova abordagem reativa para trabalhar com serviços RESTful**.

Vou colocar o projeto dentro do meu **reverse domain**.

Também quero que o projeto seja:

* **Maven**
* **Java**

Vou apenas conferir as configurações e garantir que o projeto será criado dentro da minha pasta **spring6**.

Tudo parece correto.

Para este projeto, precisarei apenas das seguintes dependências:

* **Project Lombok**
* **Reactive Web** (bibliotecas reativas de web)

Não acredito que precisaremos de mais nada neste momento.

Estou apenas conferindo novamente, pois este será **um projeto relativamente pequeno**, já que iremos focar especificamente em **explorar a funcionalidade do WebClient**.

Agora vou prosseguir e **criar o projeto**.

---

## Estrutura Inicial do Projeto

Este projeto é apenas um **stub de um projeto Spring Boot**.

Vamos dar uma olhada no arquivo **pom.xml**.

Observações:

* O **artifactId** é `spring6-webclient`
* Temos apenas as seguintes dependências:

  * **Spring Boot Starter WebFlux**
  * **Project Lombok**
  * **Dependências de teste**

Isso é **tudo o que precisamos para começar**.

No próximo vídeo, nosso projeto já estará pronto para começarmos a **explorar o uso e as funcionalidades do Spring WebClient**.

---

Spring WebFlux.fn → Spring WebClient → WebFlux Resource Server → WebFlux.fn Resource Server
