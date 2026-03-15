## 344. Configuração do Spring Security com Spring Boot

No vídeo anterior, adicionamos as dependências do **Spring Security** necessárias para permitir que este projeto se torne um **Resource Server**. Neste vídeo, o objetivo é **configurar o Spring Security** para que o projeto funcione efetivamente como um **OAuth2 Resource Server**.

Portanto, iniciaremos o processo de configuração.

## Configuração do emissor do JWT

O primeiro passo é acessar o arquivo **`application.properties`** (ou **`application.yaml`**, dependendo da configuração do projeto).

Aqui precisamos definir **onde está localizado o emissor do token JWT**, ou seja, o **Authorization Server** responsável por emitir os tokens utilizados para autenticação.

A propriedade utilizada é:

`spring.security.oauth2.resourceserver.jwt.issuer-uri`

Essa propriedade deve apontar para a URL do **Spring Authorization Server** que construímos anteriormente no curso.

No exemplo apresentado, a aplicação do Authorization Server está sendo executada em:

`http://localhost:9000`

Portanto, quando utilizarmos este projeto, é **obrigatório que o Authorization Server esteja em execução na porta 9000**, pois é nesse endereço que o **Resource Server** buscará as informações necessárias para validar os tokens JWT.

Caso o **Authorization Server não esteja em execução**, a autenticação não funcionará.

Essa configuração define:

* **De onde os tokens JWT são emitidos**
* **Onde o Resource Server deve buscar as chaves públicas necessárias para validar esses tokens**

## Configurando o Spring Security

Após configurar o emissor do JWT, o próximo passo é criar a **configuração do Spring Security**.

Para isso, criamos uma nova classe dentro do pacote de configuração, normalmente algo como:

`SecurityConfig`

O nome da classe pode ser qualquer um, mas é recomendado utilizar um nome que indique claramente que se trata de **uma classe de configuração de segurança**.

Em seguida, precisamos adicionar algumas anotações importantes.

A classe deve ser anotada com:

`@Configuration`

Essa anotação informa ao **Spring Context** que esta classe contém **definições de configuração do framework**.

Também precisamos habilitar o suporte de segurança do **WebFlux**, utilizando a anotação:

`@EnableWebFluxSecurity`

Essa anotação ativa a infraestrutura de segurança do **Spring Security para aplicações reativas baseadas em WebFlux**.

## Definindo o `SecurityWebFilterChain`

Dentro da classe de configuração, precisamos declarar um **bean** que retornará uma instância de:

`SecurityWebFilterChain`

Esse componente é responsável por definir **a cadeia de filtros de segurança utilizada pelo Spring Security em aplicações reativas**.

O método recebe como parâmetro um objeto:

`ServerHttpSecurity`

Esse objeto é utilizado para **configurar as regras de segurança da aplicação**.

A partir dele, começamos a definir a configuração de segurança.

## Desabilitando CSRF

A primeira configuração realizada é **desabilitar a proteção CSRF**.

Em aplicações **REST API**, especialmente em **microsserviços stateless**, normalmente o **CSRF não é necessário**, pois a autenticação é feita através de **tokens JWT enviados no header Authorization**.

Portanto, desabilitamos CSRF utilizando:

`csrf(...disable...)`

## Exigindo autenticação para todas as requisições

Em seguida, definimos as regras de autorização.

Utilizamos:

`authorizeExchange`

Esse método define **as regras de autorização para requisições HTTP em aplicações reativas**.

No exemplo apresentado, configuramos:

`anyExchange().authenticated()`

Isso significa que:

**todas as requisições da aplicação devem estar autenticadas.**

Ou seja, qualquer endpoint exposto pela aplicação exigirá um **token JWT válido**.

## Configurando OAuth2 Resource Server com JWT

O próximo passo é habilitar o suporte ao **OAuth2 Resource Server**.

Isso é feito utilizando:

`oauth2ResourceServer`

Em seguida, configuramos o processamento de **tokens JWT**.

Isso instrui o Spring Security a:

* Receber tokens no header `Authorization`
* Validar o token
* Verificar sua assinatura
* Extrair as informações de autenticação

## Construindo a configuração de segurança

Após definir todas as configurações, retornamos a cadeia de filtros utilizando:

`http.build()`

Isso finaliza a configuração do **Spring Security**.

A partir desse ponto, o comportamento da aplicação será o seguinte:

1. O **Spring Security intercepta todas as requisições HTTP**
2. Verifica se existe um **token JWT**
3. Consulta o **issuer configurado**
4. Obtém as **chaves públicas do Authorization Server**
5. Valida a assinatura do token
6. Caso o token seja válido, a requisição é autorizada

## Integração entre Spring Boot e Spring Security

O **Spring Boot** e o **Spring Security** trabalham em conjunto para automatizar grande parte dessa configuração.

Quando definimos:

`spring.security.oauth2.resourceserver.jwt.issuer-uri`

o Spring automaticamente:

* Descobre o endpoint de configuração do Authorization Server
* Obtém as chaves públicas
* Configura a validação do JWT

Isso simplifica bastante a implementação do **OAuth2 Resource Server**.

## Atualização da configuração devido a mudanças no Spring Security

Durante a gravação original do curso, a configuração utilizada funcionava corretamente. No entanto, versões mais recentes do **Spring Security** introduziram mudanças.

Alguns métodos utilizados anteriormente foram **marcados como deprecated a partir do Spring Security 6.1** e estão planejados para **remoção em versões futuras**, possivelmente no **Spring Security 7**.

Por esse motivo, a configuração foi atualizada para utilizar a **nova sintaxe baseada em lambdas**.

As principais mudanças foram:

### Atualização da configuração de autorização

Antes:

`authorizeExchange().anyExchange().authenticated()`

Agora:

`authorizeExchange(authorizeExchangeSpec -> authorizeExchangeSpec.anyExchange().authenticated())`

### Atualização da configuração do JWT

Antes:

`oauth2ResourceServer().jwt()`

Agora:

`oauth2ResourceServer(oAuth2ResourceServerSpec -> oAuth2ResourceServerSpec.jwt(Customizer.withDefaults()))`

### Atualização da configuração do CSRF

Antes:

`csrf().disable()`

Agora:

`csrf(ServerHttpSecurity.CsrfSpec::disable)`

## Vantagens da nova sintaxe

A nova abordagem possui algumas vantagens:

* Sintaxe mais moderna baseada em **lambdas**
* Código mais **legível**
* Melhor integração com **Java moderno**
* Compatibilidade com **versões futuras do Spring Security**

Além disso, atualizar a configuração garante que a aplicação esteja **preparada para futuras atualizações do Spring Boot**, evitando problemas quando métodos antigos forem removidos.

## Nota de Atualização (Spring Boot 4 / Spring Framework 7)

Na stack atual utilizada neste material:

* **Spring Framework 7**
* **Spring Boot 4**
* **Spring Security 7**

A configuração baseada em **lambdas** já é o padrão recomendado.

Portanto, a configuração moderna utilizando:

`authorizeExchange(...)`,
`oauth2ResourceServer(...)`,
`csrf(ServerHttpSecurity.CsrfSpec::disable)`

é a abordagem correta e compatível com as versões mais recentes do ecossistema Spring.
