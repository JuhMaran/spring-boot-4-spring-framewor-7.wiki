Nesta aula vamos realizar uma pequena configuração no **Spring Security**, para que seja possível acessar os endpoints expostos pelo Springdoc.

Anteriormente, configuramos o sistema para **proteger todos os endpoints da aplicação**, exigindo autenticação via **OAuth2**.

Isso funcionava bem porque apenas expúnhamos **endpoints da API protegidos**. Porém, agora precisamos permitir acesso **não autenticado** aos endpoints da documentação.

Portanto, precisamos liberar acesso aos seguintes endpoints:

* `/v3/api-docs`
* `/swagger-ui/**`
* `/swagger-ui.html`

Esses endpoints correspondem respectivamente a:

1. **Especificação OpenAPI em JSON**
2. **Arquivos da interface Swagger UI**
3. **Página inicial da Swagger UI**

A configuração atualizada do `SecurityFilterChain` fica da seguinte forma:

```java
@Configuration
public class SpringSecConfig {

  @Bean
  public SecurityFilterChain filterChain(HttpSecurity http) {
    http.authorizeHttpRequests(authorize -> {
        authorize
          .requestMatchers("/v3/api-docs**", "/swagger-ui/**", "/swagger-ui.html").permitAll()
          .anyRequest().authenticated();
      })
      .oauth2ResourceServer(httpSecurityOAuth2ResourceServerConfigurer -> {
        httpSecurityOAuth2ResourceServerConfigurer.jwt(Customizer.withDefaults());
      });

    return http.build();
  }

}
```

Com essa configuração:

* A **documentação da API fica pública**
* Os **endpoints da aplicação continuam protegidos**

---

### Verificando os endpoints gerados

Após iniciar a aplicação, podemos acessar:

```
http://localhost:8081/v3/api-docs
```

Esse endpoint retorna um **documento JSON contendo a especificação OpenAPI da aplicação**.

Esse JSON pode ser copiado e utilizado em diversas ferramentas de edição OpenAPI, como:

* Swagger Editor
* editores OpenAPI online
* ferramentas de geração de clientes

Ao colar o JSON em um editor OpenAPI, veremos que o documento já contém:

* Controllers
* Operações HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`)
* Schemas de dados

Por exemplo, o documento gerado inclui automaticamente operações relacionadas ao `CustomerController`, como:

* listar recursos
* buscar por ID
* criar
* atualizar
* excluir

Também são definidos automaticamente os **objetos de dados utilizados na API**.

---

### Acessando a Swagger UI

A interface interativa pode ser acessada em:

```
http://localhost:8081/swagger-ui/index.html
```

Ela permite:

* visualizar endpoints
* executar requisições diretamente no navegador
* inspecionar parâmetros e respostas

---

### Ajustes realizados na configuração de segurança

Durante a implementação foi necessário realizar alguns ajustes adicionais:

1. Adicionar **wildcards** no endpoint:

```
/v3/api-docs**
```

Isso permite acesso tanto a:

* JSON (`/v3/api-docs`)
* YAML (`/v3/api-docs.yaml`)

2. Liberar acesso ao diretório completo da Swagger UI:

```
/swagger-ui/**
```

Isso é necessário porque a página HTML inicial realiza **redirecionamento para `index.html`**, que carrega recursos adicionais.

3. Permitir download da especificação YAML:

```
/v3/api-docs.yaml
```

Sem essa liberação, o Spring Security retornaria **HTTP 401 (Unauthorized)**.

---

### Observação sobre mudança de sintaxe no Spring Security

O curso original utilizava uma sintaxe anterior que posteriormente foi **marcada como deprecated**.

A configuração apresentada acima utiliza a sintaxe mais recente introduzida em versões mais novas do Spring Boot (aproximadamente a partir do **Spring Boot 3.1**).

Essa atualização evita warnings de depreciação e mantém a compatibilidade com versões atuais do Spring.