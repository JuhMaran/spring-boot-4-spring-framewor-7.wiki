## 345. Testando com Postman

Neste vídeo, iremos testar a **configuração de segurança** que implementamos utilizando o **Postman**. O objetivo é validar se:

* Conseguimos **obter um token de acesso**
* Conseguimos **acessar os endpoints protegidos**
* A autenticação **OAuth2 com JWT** está funcionando corretamente

## Inicializando as aplicações necessárias

Antes de iniciar os testes, precisamos garantir que os serviços necessários estejam em execução.

Primeiro, iniciamos a aplicação **Reactive Mongo** construída com **WebFlux.fn**.

Após iniciar a aplicação, podemos observar no log que o servidor **Netty** está sendo executado na porta:

`8080`

Em seguida, precisamos garantir que o **Authorization Server** esteja em execução.

O **Spring Authorization Server**, construído anteriormente no curso, deve estar rodando na porta:

`9000`

Essa etapa é essencial, pois o **Resource Server** precisa consultar o Authorization Server para:

* Validar tokens JWT
* Obter as chaves públicas necessárias para verificação da assinatura do token

Se o Authorization Server **não estiver em execução**, o teste não funcionará.

## Obtendo um Access Token no Postman

Com as aplicações em execução, abrimos o **Postman**.

Lembre-se de que os endpoints da API foram configurados para utilizar o prefixo:

`/api/v3`

No Postman, acessamos a aba **Authorization** e configuramos o tipo de autenticação como:

`OAuth 2.0`

Em seguida, solicitamos um **novo Access Token** utilizando a opção:

**Get New Access Token**

Após realizar a autenticação, o Postman retornará um **JWT válido** emitido pelo **Authorization Server**.

Podemos então salvar esse token com um nome, por exemplo:

`reactive-fn`

Depois disso, selecionamos a opção:

**Use Token**

Assim, o token será automaticamente incluído no header HTTP:

`Authorization: Bearer <token>`

## Testando o endpoint protegido

Agora podemos testar um endpoint protegido da API.

Neste exemplo, realizamos uma requisição para listar as cervejas armazenadas no banco **MongoDB**.

Endpoint:

`GET /api/v3/beer`

Ao enviar a requisição com um **token válido**, a resposta retornada possui **Status Code 200 OK**, contendo os registros armazenados no banco de dados.

Isso confirma que:

* O token foi **validado com sucesso**
* A requisição foi **autenticada**
* O acesso ao endpoint foi **autorizado**

A resposta retornada contém objetos JSON representando entidades `Beer`.

Cada registro inclui campos como:

* `id`
* `beerName`
* `beerStyle`
* `upc`
* `quantityOnHand`
* `price`
* `createdDate`
* `lastModifiedDate`

Esses dados estão sendo recuperados diretamente do **MongoDB** através da aplicação reativa construída com **Spring WebFlux**.

## Testando falha de autenticação (token inválido)

Para confirmar que a segurança está funcionando corretamente, podemos realizar um teste alterando manualmente o token.

Por exemplo, modificando alguns caracteres do token JWT.

Quando enviamos a requisição novamente com esse **token corrompido**, o servidor retorna:

`401 Unauthorized`

Isso acontece porque o **Spring Security tenta validar o token**, mas a assinatura não corresponde mais à chave pública do Authorization Server.

## Testando requisição sem token

Outro teste importante é realizar a mesma requisição **sem enviar o header `Authorization`**.

Nesse caso, o resultado também será:

`401 Unauthorized`

Isso acontece porque configuramos no **Spring Security** a regra:

`anyExchange().authenticated()`

Ou seja, **todas as requisições da aplicação exigem autenticação**.

## Gerando um novo token

Se o token for modificado ou expirar, basta solicitar um novo token no Postman utilizando novamente a opção:

**Get New Access Token**

Após gerar um novo token válido e utilizá-lo na requisição, o acesso ao endpoint volta a funcionar normalmente.

## Conclusão do teste

Com esses testes podemos confirmar que:

* O **Resource Server está corretamente configurado**
* O **Spring Security está validando tokens JWT**
* O **Authorization Server está emitindo tokens válidos**
* Os endpoints estão protegidos corretamente

Esse é exatamente o comportamento esperado em uma **API protegida com OAuth2 e JWT**.

## Próximos passos

No próximo vídeo, iremos atualizar os **testes automatizados da aplicação**.

O objetivo será garantir que os **endpoints e funções implementadas no WebFlux.fn** continuem funcionando corretamente **mesmo com a segurança OAuth2 ativada**.
