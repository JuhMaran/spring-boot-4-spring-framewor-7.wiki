Nesta aula, vamos implementar o primeiro método utilizando o `RestClient` do Spring.

O primeiro passo é realizar uma pequena configuração. Precisamos criar um novo *bean* baseado no `RestTemplateBuilder`. Estamos utilizando um padrão de fábrica (*factory pattern*), onde o `RestTemplateBuilder` já configurado é usado como base para construir o `RestClient.Builder`.

O fluxo funciona da seguinte forma:

* O `RestTemplateBuilder` é instanciado primeiro, já com todas as configurações previamente definidas.
* Em seguida, ele é utilizado para criar o `RestClient.Builder`.
* Internamente, `RestClient` e `RestTemplate` compartilham a mesma infraestrutura.
* A principal diferença é que o `RestClient` oferece uma API fluente, semelhante ao `WebClient`.

### Implementação do createBeer

A implementação segue este fluxo:

1. Criamos uma instância de `RestClient` a partir do `RestClient.Builder`.
2. Executamos um `POST` para criar o recurso.
3. A API não retorna o corpo da resposta, apenas o header `Location`.
4. Recuperamos a URI do recurso criado a partir do header.
5. Executamos um `GET` utilizando essa URI para obter o objeto criado.

Pontos importantes:

* O método `retrieve()` executa a chamada HTTP.
* Não há corpo na resposta do `POST`, apenas o header `Location`.
* Por isso, realizamos uma segunda chamada (`GET`) para obter o `BeerDTO`.

### Teste

O teste utiliza um *mock server* para simular:

* A requisição `POST`
* O retorno do header `Location`
* A requisição `GET` subsequente

O teste passando indica que a implementação está correta.

### Recapitulando

* Criamos um `RestClient.Builder` baseado no `RestTemplateBuilder`.
* Utilizamos uma API fluente semelhante ao `WebClient`.
* Executamos:
  * `POST` para criar
  * `GET` para recuperar o recurso criado