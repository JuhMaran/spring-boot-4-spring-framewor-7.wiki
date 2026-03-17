Nesta aula analisaremos o **Swagger Request Validator**, desenvolvido pela **Atlassian**.

A Atlassian é conhecida por produtos amplamente utilizados no mercado, como **Confluence** e **Jira**. Trata-se de uma empresa bastante consolidada e amplamente utilizada em organizações ao redor do mundo.

Internamente, a Atlassian possui forte adoção do ecossistema **Java** e trabalha intensivamente com **APIs**. Como parte dessa estratégia, eles desenvolveram o **Swagger Request Validator**.

A Atlassian é grande defensora da abordagem **Spec-First Development**, na qual a especificação da API é definida antes da implementação. Esse conceito está profundamente incorporado na cultura da empresa.

O projeto **Swagger Request Validator** está disponível no **Maven Central**, e na documentação é possível observar que a versão mais recente disponível é `2.32.0`.

O projeto possui uma estrutura modular. O componente principal é o **swagger-request-validator-core**, que provavelmente utiliza a **Java Servlet API** para interceptar e analisar o ciclo de vida de **request** e **response**.

Entretanto, existem algumas limitações:

* **Spring WebFlux** não utiliza a **Java Servlet API**, pois é um framework **não bloqueante**.
* A partir do **Spring 6**, o framework passou a utilizar o **namespace Jakarta**, e essa biblioteca ainda não havia sido atualizada para esse novo padrão no momento da gravação.

Por esse motivo, essas duas abordagens não são suportadas diretamente.

Por outro lado, diversos frameworks compatíveis continuam utilizando a **Java Servlet API**, como:

* **Spring MVC**
* **Spring MockMvc**
* **WireMock**
* **RestAssured**

Além disso, a documentação indica suporte para integração com **Spring WebClient**, embora essa funcionalidade não tenha sido analisada em detalhe.

Apesar de a documentação ser relativamente enxuta, a ferramenta é bastante simples de utilizar.

No momento da gravação do curso, ainda não havia suporte oficial para **Spring 6**. Mesmo assim, podemos integrar o **Swagger Request Validator** com **RestAssured**, que é uma biblioteca muito popular para testes de **REST APIs**.

Nesta aula, o objetivo é adicionar as **dependências Maven necessárias**.

As dependências adicionadas são:

```xml
<rest-assured.version>5.5.6</rest-assured.version>
<atlassian-swagger-request-validator.version>2.46.0</atlassian-swagger-request-validator.version>

<dependency>
    <groupId>io.rest-assured</groupId>
    <artifactId>rest-assured</artifactId>
    <version>${rest-assured.version}</version>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>com.atlassian.oai</groupId>
    <artifactId>swagger-request-validator-restassured</artifactId>
    <version>${atlassian-swagger-request-validator.version}</version>
    <scope>test</scope>
</dependency>
```

Após adicionar as dependências, é necessário atualizar o **Maven** para garantir que todas sejam resolvidas corretamente.

### Gerenciamento de versões com Spring Boot Parent

Ao utilizar o **Spring Boot Parent POM**, muitas dependências já possuem versões gerenciadas automaticamente.

Quando uma dependência já possui versão definida no **parent pom**, não é necessário especificar a versão no `pom.xml`.

Entretanto, a dependência:

`swagger-request-validator-restassured`

não está incluída no gerenciamento do **Spring Boot Parent**, por isso precisamos especificar explicitamente a versão.

---

### Nota de Compatibilidade

Para projetos que utilizam **Java 21 ou superior**, recomenda-se utilizar:

```
swagger-request-validator 2.40.0 ou superior
```

