Nesta aula começamos a criar o primeiro teste utilizando **RestAssured**.

Criamos uma classe de teste associada ao `BeerController`, chamada:

`BeerControllerRestAssuredTest`

Este teste será executado como um **Spring Boot Test**, iniciando a aplicação completa.

Configuração inicial do teste:

* A aplicação será iniciada como **Web Application**
* Será utilizada uma **porta aleatória**

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
```

Isso é importante porque, em ambientes de **CI/CD**, não podemos assumir que portas como `8080` ou `8081` estarão disponíveis.

Para capturar a porta atribuída pelo Spring Boot utilizamos:

```java
@LocalServerPort
Integer localPort;
```

Em seguida, configuramos o **RestAssured** no método `setUp()`:

```java
@BeforeEach
void setUp() {
    RestAssured.baseURI = "http://localhost";
    RestAssured.port = localPort;
}
```

Isso configura o **endpoint base** para execução dos testes.

---

### Primeiro Teste

Criamos um teste simples para o endpoint:

```
GET /api/v1/beer
```

Exemplo de teste com RestAssured:

```java
given().contentType(ContentType.JSON)
    .when()
    .get("/api/v1/beer")
    .then()
    .assertThat().statusCode(200);
```

A sintaxe do **RestAssured** é bastante simples e expressiva.

Fluxo do teste:

```mermaid
flowchart LR
A[Teste RestAssured] --> B[HTTP Request]
B --> C[Spring Boot Application]
C --> D[Controller]
D --> E[Response HTTP]
E --> F[Validação do Status Code]
```

---

### Problema Encontrado

Ao executar o teste, ocorre uma falha:

```
401 Unauthorized
```

Isso ocorre porque o endpoint está protegido pelo **Spring Security**, e o teste não está fornecendo o **token JWT** necessário.

Nos testes tradicionais do Spring existem formas de **mockar o JWT**, mas no caso do **RestAssured** isso não é tão simples.

Como o objetivo desses testes é **validar a especificação OpenAPI**, e não testar a segurança, na próxima aula iremos **desabilitar o Spring Security apenas para os testes**.