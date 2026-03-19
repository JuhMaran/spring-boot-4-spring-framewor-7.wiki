Nesta seção do curso, trabalharemos com o novo **Spring Rest Client**.

Aqui pode surgir certa confusão, pois tradicionalmente utilizávamos o `RestTemplate`, enquanto o `WebClient` foi introduzido com a stack reativa. O `RestClient` segue o estilo de programação fluente do `WebClient`, porém continua sendo **blocking**.

Em termos práticos:

* Ele é construído sobre o `RestTemplate`
* Compartilha grande parte da configuração
* Pode inclusive ser instanciado a partir de um `RestTemplate`

### Visão Geral do Projeto

Neste ponto, realizamos uma revisão do código. Ele é praticamente idêntico ao utilizado na seção de `RestTemplate`, com pequenas diferenças — principalmente na implementação do cliente (`BeerClientImpl`).

Caso haja dúvidas sobre configuração, recomenda-se revisar a seção anterior do curso.

### Versão do Spring Boot

O projeto está utilizando a versão:

* **Spring Boot 3.3.0 RC1 (Release Candidate 1)**

Versões RC são candidatas a lançamento oficial, e para utilizá-las é necessário adicionar os repositórios de **milestone** no Maven.

### Dependências Principais

Destaques do `pom.xml`:

* `spring-boot-starter-oauth2-client`
* `spring-boot-starter-web`
* `spring-data-commons`
* `lombok`
* `spring-boot-starter-test`

Observação importante:

* Está sendo utilizada a implementação de paginação (`Page`) do **Spring Data Commons**
* Não é necessário incluir o `spring-data-jpa`
* Apenas os componentes comuns de paginação são utilizados

---

## Model (Camada de Modelo)

### `BeerDTO`

Classe simples (POJO) representando a entidade de cerveja, utilizando anotações do Lombok como `@Builder` e `@Data`.

### `BeerStyle`

Enum que define os estilos de cerveja.

### `BeerDTOPageImpl`

Classe personalizada que estende `PageImpl` para suportar paginação com Jackson.

#### Observação importante sobre Jackson

Durante a desserialização com Jackson:

* É necessário utilizar o **nome totalmente qualificado da classe (fully qualified class name)** nos generics
* Caso contrário, o Jackson não consegue mapear corretamente os tipos
* Sem isso, a lista é convertida em `LinkedHashMap`, o que quebra o binding com os POJOs

Embora isso não seja intuitivo, na prática é necessário para o correto funcionamento.

---

## Client

### Interface `BeerClient`

Define as operações disponíveis:

* `listBeers()`
* `listBeers(...)` com filtros
* `getBeerById(...)`
* `createBeer(...)`
* `updateBeer(...)`
* `deleteBeer(...)`

### Implementação `BeerClientImpl`

* Anotada com `@Service`
* Utiliza `RestClient.Builder`
* Métodos ainda estão **stubbed** (não implementados)

Durante a seção, esses métodos serão implementados.

O principal objetivo aqui é ensinar o uso do `RestClient`, cuja sintaxe é muito semelhante ao `WebClient`.

---

## Configuração

### OAuth2

A classe `OAuthClientInterceptor`:

* Intercepta requisições HTTP
* Obtém um token OAuth2 via `OAuth2AuthorizedClientManager`
* Adiciona o header `Authorization` com o token Bearer

Se não houver credenciais válidas:

* Lança `IllegalStateException`

### `RestTemplateBuilderConfig`

Responsável por:

* Configurar o `OAuth2AuthorizedClientManager`
* Configurar o `RestTemplateBuilder`
* Adicionar o interceptor OAuth2
* Definir a `rootUrl` com `DefaultUriBuilderFactory`

---

## Testes

O projeto possui dois tipos de testes:

### 1. Testes com Mock

* Testam o `RestClient` sem necessidade de servidor
* Utilizam objetos simulados

### 2. Testes de Integração (Live)

* Executam chamadas reais
* Requerem:

  * Servidor da aplicação
  * Servidor de autorização OAuth2

---

## Abordagem de Desenvolvimento

Será utilizada a abordagem de **Test-Driven Development (TDD)**:

1. Os testes já estão definidos
2. A interface `BeerClient` atua como abstração
3. A implementação será construída para satisfazer os testes
4. Cada funcionalidade será implementada e validada incrementalmente

---

## Considerações Finais

Este projeto serve como base para:

* Explorar o uso do `RestClient`
* Implementar chamadas REST em estilo fluente
* Trabalhar com autenticação OAuth2
* Validar comportamento com testes automatizados

Recomenda-se:

* Utilizar o código-fonte disponibilizado no GitHub como ponto de partida
* Acompanhar a implementação junto com o instrutor
* Praticar codificando simultaneamente para melhor aprendizado

---

## Nota sobre Versões

O conteúdo do curso utiliza:

* Spring Boot 3.4.0 (RC/milestone)

Enquanto o ambiente de referência atual considera:

* Spring Boot 4.1.0-SNAPSHOT
* Spring Framework 7

Possíveis ajustes ao migrar versões:

* APIs relacionadas ao `RestClient` podem ter evoluído
* Configurações de OAuth2 podem sofrer pequenas alterações
* Dependências podem exigir atualização de versões compatíveis

Recomenda-se sempre validar:

* Documentação oficial
* Notas de release (release notes)
* Compatibilidade entre Spring Boot e Spring Framework