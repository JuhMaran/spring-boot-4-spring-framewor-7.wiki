Nesta aula vamos começar a analisar o **Springdoc**. Trata-se de uma biblioteca que podemos adicionar ao nosso projeto para ajudar a **gerar documentação OpenAPI automaticamente**.

A ideia principal é que o Springdoc utilize **reflection sobre o código da aplicação** para gerar a **OpenAPI Specification**. Para utilizá-lo, basta adicionar a dependência correspondente ao projeto.

O Springdoc possui muitas funcionalidades, e não é possível explorar todas aqui. Entretanto, ele cumpre muito bem o papel de **gerar uma especificação inicial da API**.

Uma estratégia comum é:

1. Utilizar uma ferramenta como o Springdoc para **gerar automaticamente a especificação inicial**.
2. A partir dessa especificação, **editar manualmente o documento**.
3. Evoluir o desenvolvimento adotando a abordagem **spec-first development**.

Quando já existe um projeto em funcionamento (como neste curso), essa é uma ótima forma de **gerar rapidamente uma documentação OpenAPI básica a partir do código-fonte** e posteriormente mantê-la manualmente.

Uma funcionalidade importante fornecida pelo Springdoc é a **Swagger UI**, uma interface web interativa para explorar a API.

Endpoints gerados pelo Springdoc:

* Interface Swagger UI

  ```
  /swagger-ui.html
  ```

* Endpoint com a especificação OpenAPI em JSON

  ```
  /v3/api-docs
  ```

Esses endpoints permitem visualizar a especificação e interagir com a API.

Outro ponto importante é **utilizar a versão correta da biblioteca**:

* **Versão 2.x** → compatível com **Spring Framework 6+**
* **Versão 1.x** → utilizada com **Spring Framework 5**

A versão anterior possui diferenças importantes e **não funciona com versões mais recentes do Spring**.

O Springdoc também oferece **starter dependencies**, que agregam várias bibliotecas relacionadas. Entre elas:

* suporte a **Spring Security**
* suporte a **Spring WebFlux** (caso o projeto utilize WebFlux em vez de Web MVC)

Como neste projeto utilizamos **Spring Web MVC**, a dependência adequada é:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
</dependency>
```

Além disso, adicionamos o starter comum para suporte adicional:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-common</artifactId>
</dependency>
```

Após adicionar as dependências, é necessário **recarregar o projeto Maven** para que o IntelliJ reconheça as novas bibliotecas.

Na próxima aula iremos **configurar o Springdoc para gerar a especificação OpenAPI**.