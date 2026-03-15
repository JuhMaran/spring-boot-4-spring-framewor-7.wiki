## 348. Configuração do Spring Security

Nesta aula, vamos configurar o **Spring Security** para gerenciar a **autorização OAuth2**.

Na tela, temos o arquivo `application.properties`. Caso você tenha concluído a seção anterior do curso que utilizava **RestTemplate**, onde configuramos o OAuth2 para esse cliente, perceberá que essa configuração é **muito semelhante**. Muitas das propriedades são praticamente as mesmas.

A propriedade principal que precisamos configurar é a **`token-uri`**, localizada na linha dois.
No exemplo apresentado, utilizamos `springauth` como identificador. Esse valor pode ser definido com qualquer nome que você desejar. No exemplo, foi utilizado `springauth` para representar o **Spring Authorization Server**.

Também precisamos definir as propriedades de **registration** para `springauth`. Nesse ponto:

* O nome do cliente é definido como `springauth`, apenas para manter consistência.
* O **client-id** e o **client-secret** correspondem às credenciais que configuramos previamente no **Spring Authorization Server**.
* Estamos solicitando dois **scopes**:

  * `message.read`
  * `message.write`
* Em seguida, definimos o **authorization grant type** como `client_credentials`.
* Por fim, indicamos que o **provider** utilizado é `springauth`.

Observe que a propriedade `provider` faz referência à configuração definida anteriormente na seção `provider`. Assim, o bloco de **registration** aponta para o **provider** correspondente.

Essas propriedades são utilizadas pelo **Spring Boot** e pelo **Spring Security** para realizar **auto-configuração** de diversos componentes internos.

Com base nessas configurações, iremos criar um componente chamado **`ReactiveOAuth2AuthorizedClientManager`**, que será responsável por gerenciar os **clientes autorizados** que utilizarão OAuth2.

## Criando a classe de configuração de segurança

Agora vamos criar uma nova classe Java chamada `SecurityConfig`.

Essa classe será anotada com `@Configuration`, indicando ao **Spring** que ela contém **definições de beans**.

Dentro dela, criaremos um método anotado com `@Bean`, responsável por expor um **`ReactiveOAuth2AuthorizedClientManager`** no contexto da aplicação.

O método recebe dois componentes importantes que são automaticamente disponibilizados pelo **Spring Boot**, graças às propriedades configuradas anteriormente:

* `ReactiveClientRegistrationRepository`
* `ReactiveOAuth2AuthorizedClientService`

Esses dois componentes representam:

* **Repositório de registros de clientes OAuth2** configurados na aplicação
* **Serviço responsável por armazenar e recuperar clientes autorizados**

## Configurando o fluxo OAuth2

Em seguida, criamos um **`ReactiveOAuth2AuthorizedClientProvider`** utilizando o **builder** `ReactiveOAuth2AuthorizedClientProviderBuilder`.

Nesse ponto configuramos o fluxo:

`clientCredentials`

Esse fluxo corresponde ao **Client Credentials Grant**, que é utilizado quando **uma aplicação se autentica diretamente em outra**, sem a presença de um usuário final.

Esse cenário é muito comum em **integrações entre serviços** ou **comunicação entre microservices**.

## Criando o Authorized Client Manager

Depois disso, criamos uma instância de:

`AuthorizedClientServiceReactiveOAuth2AuthorizedClientManager`

Esse objeto recebe dois parâmetros:

* `clientRegistrationRepository`
* `authorizedClientService`

Esses componentes permitem que o **manager** saiba:

* quais clientes OAuth2 existem
* como gerenciar os tokens associados a esses clientes

Em seguida, associamos ao manager o **provider** criado anteriormente através do método:

`setAuthorizedClientProvider()`

Isso informa ao manager **qual fluxo OAuth2 deve ser utilizado** para obter tokens.

Por fim, retornamos esse objeto como **bean do Spring**.

## Papel dessa configuração na arquitetura da aplicação

Resumindo o que esta configuração faz:

1. O **Spring Boot** lê as propriedades definidas em `application.properties`.
2. Essas propriedades são automaticamente **vinculadas (binding)** a objetos internos do **Spring Security**.
3. Utilizamos esses objetos para criar um **`ReactiveOAuth2AuthorizedClientManager`**.
4. Esse manager será responsável por:

   * solicitar **tokens JWT** ao **Authorization Server**
   * gerenciar o ciclo de vida desses tokens.

Esse componente é **fundamental** porque será utilizado posteriormente na configuração do **`WebClient`**.

No próximo vídeo, veremos exatamente como integrar esse **Authorized Client Manager** ao **WebClient**, permitindo que ele **obtenha automaticamente um token OAuth2 e o envie nas requisições aos Resource Servers**.