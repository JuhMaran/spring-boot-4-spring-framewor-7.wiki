## Configuração Global do WebClient

Nesta aula iremos resolver um problema importante da implementação atual.

Até o momento, a **URL base utilizada pelo `WebClient` está hardcoded no código**. Ou seja, o endereço está definido diretamente na classe que cria o cliente HTTP.

Embora isso funcione durante o desenvolvimento, **não é uma boa prática em aplicações Spring**, principalmente quando trabalhamos com diferentes ambientes de execução.

## Problema do Hardcoding de URLs

Atualmente, a URL base do `WebClient` está definida diretamente no `WebClient.Builder`.

Isso significa que o endereço do servidor está fixo no código, por exemplo:

```
http://localhost:8080
```

Em aplicações reais, esse valor quase sempre muda dependendo do ambiente.

Normalmente temos diferentes ambientes como:

* **Sandbox / Development**
* **Test**
* **Staging**
* **Production**

Cada um desses ambientes pode possuir **hosts diferentes**.

Por esse motivo, a prática recomendada é **externalizar esse tipo de configuração**, permitindo que o valor seja alterado sem modificar o código-fonte.

## Externalizando a configuração

A solução consiste em mover a URL base para o arquivo de configuração da aplicação.

No exemplo apresentado pelo instrutor, isso foi feito no arquivo:

```
application.properties
```

Criando a seguinte propriedade:

```
webclient.rooturl=http://localhost:8080
```

Dessa forma, o valor da URL passa a ser **configurado externamente**, podendo ser facilmente alterado conforme o ambiente.

## Criando uma classe de configuração

Após externalizar a propriedade, precisamos criar uma classe responsável por **configurar globalmente o `WebClient`**.

Para isso criamos uma classe chamada:

```
WebClientConfig
```

Essa classe é anotada com:

```
@Configuration
```

O que indica ao Spring que ela define **configurações de beans da aplicação**.

## Injeção da propriedade com `@Value`

Dentro da classe de configuração, precisamos acessar o valor definido no arquivo de propriedades.

Isso é feito utilizando a anotação:

```
@Value("${webclient.rooturl}")
```

Esse valor é injetado via **construtor da classe**, sendo armazenado em um atributo:

```
private final String rootUrl;
```

Utilizar um atributo `final` é uma boa prática, pois indica que o valor **não deve ser alterado após a inicialização da classe**.

## Utilizando `WebClientCustomizer`

A classe de configuração implementa a interface:

```
WebClientCustomizer
```

Essa interface permite **customizar globalmente o `WebClient.Builder`** utilizado pela aplicação.

Ao implementar essa interface, precisamos sobrescrever o método:

```
customize(WebClient.Builder webClientBuilder)
```

Dentro desse método configuramos o `baseUrl` do cliente:

```
webClientBuilder.baseUrl(rootUrl);
```

A partir desse momento, **qualquer `WebClient.Builder` criado pelo Spring já terá essa URL base configurada automaticamente**.

Isso centraliza a configuração e evita repetição de código.

## Simplificando a implementação do cliente

Após definir essa configuração global, podemos simplificar a implementação da classe cliente.

Antes, o código criava o `WebClient` da seguinte forma:

* definia manualmente o `baseUrl`
* construía o cliente com `builder.build()`

Agora, como o `baseUrl` já está configurado globalmente, **não precisamos mais definir esse valor dentro da implementação do cliente**.

Isso torna o código:

* mais limpo
* mais reutilizável
* mais fácil de manter

## Executando os testes novamente

Após realizar essa refatoração, executamos novamente os testes da aplicação.

Mesmo com a mudança na configuração, **os testes continuam funcionando normalmente**.

Isso acontece porque **apenas movemos a configuração da URL para um arquivo externo**, sem alterar a lógica de funcionamento do cliente.

## Vantagens dessa abordagem

Externalizar a configuração da URL base traz várias vantagens importantes:

### 1. Flexibilidade entre ambientes

A URL pode ser alterada facilmente em:

* `application.properties`
* variáveis de ambiente
* parâmetros de deployment

Sem necessidade de recompilar a aplicação.

---

### 2. Melhor manutenção

A configuração fica centralizada em um único local, evitando valores duplicados espalhados pelo código.

---

### 3. Melhor aderência às boas práticas do Spring

O Spring incentiva fortemente o uso de **configuração externa**, principalmente para:

* URLs de serviços
* credenciais
* endpoints
* configurações específicas de ambiente

# Nota de atualização de versão

No ambiente atualizado (**Spring Framework 7**, **Spring Boot 4**, **WebFlux 4.0.3**), a configuração pode ser implementada de forma ligeiramente diferente.

Em vez de implementar `WebClientCustomizer`, uma abordagem comum é **definir explicitamente um bean `WebClient.Builder`** na configuração:

```
@Bean
WebClient.Builder webClientBuilder() {
    return WebClient.builder();
}
```

A URL base pode continuar sendo configurada via propriedades externas, como:

```
webclient.rootUrl: http://localhost:8080
```

Utilizando **YAML (`application.yaml`)**, que é uma prática comum em projetos modernos Spring Boot.

Essa abordagem segue a mesma ideia apresentada pelo instrutor: **separar a configuração do código da aplicação**, permitindo que o comportamento do `WebClient` seja facilmente ajustado conforme o ambiente de execução.

---

Documentação oficial:
[https://spring.io/guides/gs/reactive-rest-service](https://spring.io/guides/gs/reactive-rest-service)