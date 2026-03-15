Com as mudanças realizadas em nossa aplicação — especificamente a adição de **segurança** — todos os testes de controller passaram a falhar.

Se executarmos os testes agora, veremos que **todos os testes de controller estão quebrados**, pois eles **não estão configurados para lidar com a segurança do Spring Security**.

Para corrigir isso, precisamos realizar algumas etapas.

## Adicionando dependências de teste do Spring Security

O primeiro passo é adicionar dependências de teste no **Maven**.

Precisamos incluir duas dependências:

1. `spring-security-test`
2. `spring-security-oauth2-client`

Essas dependências devem possuir **escopo `test`**, pois **não são necessárias em tempo de execução**, apenas durante a execução dos testes.

**Dependências utilizadas pelo instrutor:**

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-oauth2-client</artifactId>
    <scope>test</scope>
</dependency>
```

### Observação importante

Caso a dependência `spring-security-oauth2-client` **não seja adicionada**, ocorrerá um erro de **classe não encontrada** durante a execução dos testes.

Mesmo que a aplicação utilize **OAuth2 Resource Server**, e não um cliente OAuth2 propriamente dito, **os testes precisam dessa dependência** para simular o processo de autenticação.

## Dependência utilizada na implementação atual (Spring Boot 4)

Na implementação atual baseada em **Spring Boot 4** e **Spring Framework 7**, foi utilizada a seguinte dependência:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security-oauth2-resource-server-test</artifactId>
    <scope>test</scope>
</dependency>
```

Essa dependência já fornece suporte para **testes de aplicações que utilizam OAuth2 Resource Server**, simplificando a configuração do ambiente de teste.

## Ajustando os testes de controller

Depois de adicionar as dependências, precisamos ajustar os testes.

Quando executamos os testes sem autenticação, o Spring Security bloqueia as requisições e retorna:

```
403 Forbidden
```

Isso acontece porque as requisições de teste **não estão autenticadas**.

Para resolver isso, utilizamos um **mock de autenticação OAuth2** nos testes.

O Spring Security fornece o método:

```java
mockOAuth2Login()
```

Esse método cria **um usuário OAuth2 simulado**, com permissões básicas, permitindo que os testes passem pelo filtro de segurança.

Nos testes de controller, adicionamos:

```java
.mutateWith(mockOAuth2Login())
```

Exemplo simplificado:

```java
webTestClient
  .mutateWith(mockOAuth2Login())
  .get()
  .uri(BeerController.BEER_PATH)
  .exchange()
  .expectStatus().isOk();
```

### O que `mutateWith()` faz?

O método `mutateWith()` permite **modificar a configuração do `WebTestClient` para aquela requisição específica**, aplicando customizações como:

* autenticação simulada
* configuração de segurança
* headers adicionais

Nesse caso, ele **injeta um contexto de segurança OAuth2 mockado** na requisição.

## Problema adicional: filtro CSRF

Mesmo após configurar o mock de autenticação, ainda pode ocorrer falha com erro:

```
403 Forbidden
```

Isso acontece porque o **filtro CSRF está sendo acionado**.

O **CSRF (Cross-Site Request Forgery)** é uma proteção utilizada principalmente em aplicações baseadas em **sessão e navegador**.

Entretanto, em **APIs REST**, normalmente **CSRF não é necessário**, pois as requisições são autenticadas por tokens (como JWT).

Portanto, precisamos **desabilitar CSRF** na configuração de segurança.

## Atualizando a configuração de segurança

Arquivo: `SecurityConfig.java`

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
        oAuth2ResourceServerSpec.jwt(Customizer.withDefaults()));
    return http.build();
  }

}
```

### Nota sobre CSRF

Para evitar falhas nos testes ou em chamadas REST, normalmente configuramos:

```java
http.csrf(csrf -> csrf.disable());
```

Isso ocorre porque **CSRF não é aplicável para APIs RESTful baseadas em JWT**.

## Atualizando todos os testes

Após resolver os problemas de dependência e autenticação, ainda precisamos realizar um último passo.

Cada teste de controller deve incluir:

```java
.mutateWith(mockOAuth2Login())
```

Isso precisa ser feito **em todos os métodos de teste**, por exemplo:

* testes do `BeerController`
* testes do `CustomerController`

Caso contrário, os testes continuarão falhando com erro de autenticação.

## Recapitulando os passos da aula

Para que os testes funcionem corretamente após a adição de **Spring Security com OAuth2 Resource Server**, precisamos:

### 1. Adicionar dependências de teste

* `spring-security-test`
* `spring-security-oauth2-client`

ou utilizar:

```
spring-boot-starter-security-oauth2-resource-server-test
```

### 2. Ajustar a configuração de segurança

Desabilitar CSRF quando apropriado para APIs REST:

```java
http.csrf(csrf -> csrf.disable());
```

### 3. Simular autenticação nos testes

Adicionar em cada teste:

```java
.mutateWith(mockOAuth2Login())
```

Isso cria um **usuário OAuth2 simulado**, permitindo que o `WebTestClient` execute as requisições autenticadas.

---

Com essas alterações, **todos os testes de controller voltarão a passar normalmente**, mesmo com a segurança baseada em **JWT OAuth2 Resource Server** habilitada.


