## 346. Testes com `WebTestClient` utilizando JWT

Neste ponto do projeto, a nova configuração de **segurança** implementada quebrou todos os nossos testes. Em particular, os testes do endpoint de **beer**.

Se executarmos os testes agora, eles irão falhar. Isso ocorre porque **ainda não configuramos o mock de autenticação no `WebTestClient`**.

A técnica utilizada aqui é **a mesma que foi aplicada na seção anterior**, quando estávamos trabalhando com a configuração tradicional do **Spring MVC**. Agora, precisamos aplicar essa mesma abordagem ao **WebFlux.fn**.

Apesar da forma de configuração dos endpoints ser diferente, **internamente o Spring continua executando as mesmas funcionalidades**. Ou seja:

* O mecanismo de segurança continua o mesmo.
* Apenas a forma de expor os endpoints mudou (agora utilizando **functional endpoints** do WebFlux).

Portanto, **os testes são praticamente idênticos** aos que fizemos anteriormente.

## Adicionando dependências de teste no Maven

Primeiramente, precisamos adicionar **dependências adicionais de teste** no `pom.xml`.

Essas dependências devem ser incluídas com **`scope` igual a `test`**, pois serão utilizadas apenas durante a execução dos testes.

### Dependências necessárias

1. **Spring Security Test**

Dependência responsável por fornecer utilitários de teste para **Spring Security**, incluindo suporte a mocks de autenticação.

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

A versão dessa dependência será **gerenciada automaticamente pelo Spring Boot**.

2. **OAuth2 Client (para suporte ao mock de login)**

Também precisamos adicionar a dependência:

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-oauth2-client</artifactId>
    <scope>test</scope>
</dependency>
```

Essa dependência fornece suporte ao **mock de autenticação OAuth2** utilizado nos testes.

Observação importante:

* Neste projeto estamos desenvolvendo **apenas um Resource Server**, portanto **não precisamos dessa dependência em runtime**.
* Ela é necessária **somente para os testes**, por isso permanece com `scope` **test**.

Caso futuramente o projeto passe a realizar **chamadas externas para outros serviços OAuth2**, então essa dependência deveria ser movida para o **escopo padrão** (sem `test`).

## Atualizando os testes com autenticação mock

Após importar as dependências Maven, voltamos para o teste do endpoint.

No teste, utilizaremos o método:

```java
.mutateWith(mockOAuth2Login())
```

Esse método **altera a configuração do `WebTestClient`**, adicionando um **usuário autenticado com um JWT mockado**.

Para utilizar esse recurso, é necessário importar:

```java
import static org.springframework.security.test.web.reactive.server.SecurityMockServerConfigurers.mockOAuth2Login;
```

## Executando o teste

Após adicionar `.mutateWith(mockOAuth2Login())`, o teste volta a funcionar corretamente.

O motivo é que agora o `WebTestClient` está enviando a requisição **como um usuário autenticado**, atendendo à exigência da configuração de segurança definida em `SecurityConfig`.

## Ajustes adicionais nos testes

Durante a execução dos testes, foi identificado outro problema.

Alguns testes estavam **preparando dados de teste**, porém **não estavam utilizando autenticação**.

Portanto, foi necessário adicionar:

```java
.mutateWith(mockOAuth2Login())
```

em **mais de um método**, especificamente nos pontos onde os dados de teste eram enviados ou recuperados.

Após aplicar essa alteração nos dois métodos necessários, os testes passaram novamente.

## Aplicando a correção a todos os testes

Agora precisamos adicionar essa mesma linha a **todos os métodos de teste restantes**.

Ou seja, cada teste que utilizar o `WebTestClient` deve conter:

```java
.mutateWith(mockOAuth2Login())
```

Não é necessário demonstrar isso repetidamente, pois trata-se apenas de **uma linha adicional em cada método de teste**.

Essa atualização foi aplicada e enviada ao **repositório GitHub do projeto**.

## Recapitulando

Nesta aula aprendemos como **adaptar testes do `WebTestClient` para funcionar com autenticação JWT** em aplicações **Spring WebFlux.fn**.

O processo consiste em:

1. Adicionar dependências de teste do **Spring Security**.
2. Utilizar `mockOAuth2Login()` para simular autenticação.
3. Aplicar `.mutateWith(mockOAuth2Login())` no `WebTestClient`.

Exemplo:

```java
webTestClient
    .mutateWith(mockOAuth2Login())
    .patch()
    .uri(BeerRouterConfig.BEER_PATH_ID, 999)
    .body(Mono.just(BeerServiceImplTest.getTestBeer()), BeerDTO.class)
    .exchange()
    .expectStatus().isNotFound();
```

Esse mock **injeta um JWT autenticado no contexto da requisição**, permitindo que os testes passem pela camada de segurança configurada no **OAuth2 Resource Server**.

## Configuração de segurança utilizada

A segurança da aplicação está configurada na classe `SecurityConfig`:

```java
@Configuration
@EnableWebFluxSecurity
public class SecurityConfig {

  @Bean
  SecurityWebFilterChain securityWebFilterChain(ServerHttpSecurity http) {
    http
      .authorizeExchange(authorizeExchangeSpec ->
          authorizeExchangeSpec.anyExchange().authenticated())
      .oauth2ResourceServer(oAuth2ResourceServerSpec ->
          oAuth2ResourceServerSpec.jwt(Customizer.withDefaults()))
      .csrf(ServerHttpSecurity.CsrfSpec::disable);

    return http.build();
  }

}
```

### Explicação da configuração

Essa configuração define que:

1. **Todas as requisições devem estar autenticadas**

```java
.anyExchange().authenticated()
```

2. A aplicação atua como um **OAuth2 Resource Server**

```java
.oauth2ResourceServer(...jwt(...))
```

Ou seja, a autenticação será feita através de **tokens JWT**.

3. O **CSRF foi desabilitado**

```java
.csrf(ServerHttpSecurity.CsrfSpec::disable)
```

Isso é comum em **APIs REST stateless**, onde a autenticação ocorre via **token**.

## Observação sobre versões (Spring Boot 4 / Spring Framework 7)

Na implementação moderna utilizada:

* **Spring Boot 4**
* **Spring Framework 7**
* **Java 25**
* **Jackson 3**

Não houve mudanças relevantes na forma de utilizar:

* `mockOAuth2Login()`
* `WebTestClient`
* `SecurityMockServerConfigurers`

Portanto, **o mesmo padrão apresentado pelo instrutor continua válido** nas versões atuais do framework.
