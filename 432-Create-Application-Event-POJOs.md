Nesta aula, iniciamos a configuração dos POJOs necessários para trabalhar com **Spring Application Events**.

Primeiramente, organizamos esses objetos em um pacote específico chamado `events`. Em seguida, criamos uma classe representando um evento, seguindo uma convenção de nomenclatura clara, como `BeerCreatedEvent`, indicando que se trata de um evento de criação.

O caso de uso abordado é a implementação de **auditoria baseada em eventos**. A ideia é que, sempre que uma entidade `Beer` for criada, atualizada ou removida, um evento correspondente seja disparado. Nesta etapa, o foco está apenas no evento de criação.

Dentro do POJO, são definidos:

* A entidade `Beer`, representando o objeto afetado
* Um objeto `Authentication`, proveniente do Spring Security, permitindo identificar **quem realizou a ação**

É importante utilizar a interface `Authentication` do Spring Security Core, pois existem várias implementações possíveis.

Sobre o uso do Lombok:

* Evita-se a anotação `@Data`, pois ela gera automaticamente `toString()`, `equals()` e `hashCode()`
* Como a entidade `Beer` possui relacionamentos, isso pode causar **loops circulares**
* Portanto, utilizam-se apenas `@Getter` e `@Setter`

Em resumo, este POJO representa o **payload do evento**, contendo os dados necessários para auditoria.