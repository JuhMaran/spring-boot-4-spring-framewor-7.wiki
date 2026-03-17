Para permitir a execução dos testes com **RestAssured**, precisamos desabilitar o **Spring Security** durante os testes.

A forma mais simples de fazer isso é utilizando **profiles do Spring**.

Na configuração original de segurança:

`SpringSecConfig`

adicionamos a annotation:

```java
@Profile("!test")
```

Isso significa que essa configuração **não será carregada quando o profile `test` estiver ativo**.

O operador `!` (também conhecido como *bang*) indica **negação de profile**.

---

### Ativando o Profile de Teste

Na classe de teste adicionamos:

```java
@ActiveProfiles("test")
```

Assim, durante os testes, o profile `test` será ativado.

---

### Criando uma Configuração de Segurança para Testes

Dentro da classe de teste criamos uma configuração alternativa:

```java
@Configuration
public static class TestConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(authorize -> {
            authorize.anyRequest().permitAll();
        });

        return http.build();
    }
}
```

Essa configuração permite **acesso irrestrito a todos os endpoints**.

Fluxo de configuração:

```mermaid
flowchart TD
A[Test Profile Ativo] --> B[SpringSecConfig ignorado]
B --> C[TestConfig carregado]
C --> D[SecurityFilterChain customizado]
D --> E[Permitir todas requisições]
```

---

### Importando a Configuração de Teste

Para utilizar essa configuração no teste:

```java
@Import(BeerControllerRestAssuredTest.TestConfig.class)
```

Também adicionamos:

```java
@ComponentScan(basePackages = "guru.springframework.spring7restmvc")
```

Isso garante que o **component scan da aplicação continue funcionando**.

---

### Resultado

Agora o teste executa corretamente:

1. A aplicação Spring Boot é iniciada
2. O RestAssured realiza uma requisição HTTP
3. O endpoint responde com `200 OK`

Antes de integrar o **Swagger Request Validator**, é importante garantir que o teste básico esteja funcionando.