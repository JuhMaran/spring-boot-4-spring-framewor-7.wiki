## 340. Configuração do Spring Security com Spring Boot

Nesta aula iremos configurar o **Spring OAuth Resource Server** dentro da aplicação **WebFlux**. 
O primeiro passo é definir algumas configurações no arquivo **`application.properties`** (ou **`application.yaml`**, dependendo da configuração do projeto). Precisamos informar **de onde a aplicação obterá as informações de autenticação**.  
Para isso utilizamos a propriedade:

```properties
spring.security.oauth2.resourceserver.jwt.issuer-uri
```

Essa propriedade define **o endereço do Authorization Server responsável por emitir os tokens JWT** que serão validados pelo Resource Server.  
Neste curso continuaremos utilizando o **Spring Authorization Server** que foi configurado anteriormente. Portanto, devemos apontar essa propriedade para a URL onde o servidor de autenticação está sendo executado.  
No exemplo do instrutor, o servidor foi configurado para rodar em: 

`http://localhost:9000`

Essa configuração permite que o **Resource Server descubra automaticamente os metadados do Authorization Server**, incluindo as **chaves públicas utilizadas para validar os tokens JWT**.  
Em termos conceituais, o que estamos dizendo para o Spring Security é:  
* Este projeto será um **OAuth 2 Resource Server**
* Os **tokens JWT** utilizados para autenticação serão emitidos por um **Authorization Server específico**
* O Spring Security deverá **validar automaticamente esses tokens em cada requisição**

## Criação da classe de configuração de segurança

Depois de configurar o `issuer-uri`, precisamos criar a **configuração de segurança da aplicação**.  
Para isso criamos uma classe Java chamada:  

```java
SecurityConfig
```

Essa classe será responsável por definir **as regras de segurança da aplicação WebFlux**. 
Primeiro, a classe deve ser anotada com:  
* `@Configuration`
* `@EnableWebFluxSecurity`

A anotação `@EnableWebFluxSecurity` habilita o **mecanismo de segurança reativo do Spring Security**, necessário para aplicações baseadas em **Spring WebFlux**.

## Configuração do Security Filter Chain

Em aplicações WebFlux, a segurança é configurada através de um **`SecurityWebFilterChain`**.  
Esse componente funciona como uma **cadeia de filtros reativos**, responsável por interceptar todas as requisições HTTP e aplicar as regras de autenticação e autorização.  
Para isso, criamos um método anotado com:

```java
@Bean
```

Esse método recebe como parâmetro o objeto:

```java
ServerHttpSecurity
```

Esse objeto é utilizado para **definir a configuração de segurança da aplicação**.

## Protegendo todos os endpoints da aplicação

Dentro da configuração, definimos a política de autorização utilizando:

```java
authorizeExchange
```

Esse método define **como as requisições HTTP devem ser autorizadas**.  
Na configuração apresentada na aula, utilizamos:

```java
anyExchange().authenticated()
```

Isso significa que:
* **qualquer requisição HTTP**
* para **qualquer endpoint da aplicação**
* **deve estar autenticada**

Em outras palavras, **todos os endpoints da API estarão protegidos**.

## Habilitando OAuth2 Resource Server com JWT

Após definir as regras de autorização, configuramos o suporte a **OAuth2 Resource Server** utilizando tokens **JWT**.  
Isso é feito através da configuração:

```java
oauth2ResourceServer().jwt()
```

Com essa configuração, o Spring Security passa a:  
1. Interceptar requisições HTTP
2. Verificar se existe um **Bearer Token**
3. Validar o **JWT recebido**
4. Confirmar se o token foi emitido pelo **issuer configurado**
5. Autorizar a requisição caso o token seja válido

Embora a configuração pareça simples, internamente o Spring Security executa diversas etapas complexas, como:  
* descoberta automática de metadados do Authorization Server
* obtenção das chaves públicas para verificação de assinatura
* validação de expiração do token
* criação do contexto de segurança reativo

## Depreciação da sintaxe antiga

Durante a aula, o instrutor mostra que a sintaxe original utilizada para configurar a segurança foi **marcada como deprecated no Spring Security 6.1**.  
Essa API foi marcada para remoção futura, possivelmente no **Spring Security 7**.  
A sintaxe antiga era semelhante a:

```java
http.authorizeExchange().anyExchange().authenticated().and().oauth2ResourceServer().jwt()
```

Por esse motivo, foi necessário realizar **uma pequena atualização na sintaxe da configuração**.  
A nova abordagem utiliza **lambdas para configurar os componentes**, tornando o código mais moderno e alinhado com o estilo de configuração atual do Spring Security.

## Configuração atualizada recomendada

A configuração atual utiliza:  
* `authorizeExchange` com expressão lambda
* `oauth2ResourceServer` com `jwt(Customizer.withDefaults())`

O uso de `Customizer.withDefaults()` indica que o Spring Security utilizará **as configurações padrão para validação de JWT**, baseadas nas propriedades definidas no arquivo de configuração da aplicação.  
Essa abordagem:  
* remove APIs obsoletas
* simplifica a configuração
* garante compatibilidade com **versões futuras do Spring Security**

## Recapitulando a configuração do Resource Server

Para transformar a aplicação em um **OAuth2 Resource Server**, realizamos apenas dois passos principais:

### 1. Configurar o Authorization Server

Definimos a propriedade:

`spring.security.oauth2.resourceserver.jwt.issuer-uri`

Esse valor aponta para o **Spring Authorization Server** que emite os tokens JWT.

### 2. Configurar o Spring Security

Criamos uma classe `SecurityConfig` contendo:  
* `@EnableWebFluxSecurity`
* um `@Bean` que retorna `SecurityWebFilterChain`
* regras de autorização com `authorizeExchange`
* configuração de **OAuth2 Resource Server com JWT**

## Nota sobre diferenças de implementação (atualização de versões)

Na implementação original do curso:  
* **Spring Boot 3.4**
* **Spring Security 6**
* configuração em **`application.properties`**
* `issuer-uri` apontando para **porta 9000**

Na implementação atual utilizada:   
* **Spring Boot 4**
* **Spring Framework 7**
* **Java 25**
* configuração em **`application.yaml`**
* `issuer-uri` configurado como:

`http://localhost:9090`

A diferença de porta ocorre porque o **Spring Authorization Server foi configurado para rodar em outra porta**, evitando conflitos com outras aplicações.  
Fora essa alteração, **o mecanismo de configuração do OAuth2 Resource Server permanece conceitualmente o mesmo nas versões mais recentes do Spring**.














