Nesta aula, realizamos a configuração inicial para suportar cache com Spring Boot.

O primeiro passo é adicionar a dependência `spring-boot-starter-cache`. Esse starter traz:

* Dependências básicas de cache
* Auto-configuração do Spring Boot para cache

Apenas adicionar a dependência não ativa o cache. É necessário habilitá-lo explicitamente.

Como não há uma classe de configuração específica para cache, a anotação é aplicada diretamente na classe principal da aplicação utilizando `@EnableCaching`. Essa anotação é fundamental, pois ativa a auto-configuração de cache do Spring Boot.

Após importar corretamente as dependências Maven, o Spring passa a reconhecer a anotação.

Por padrão, como nenhuma implementação específica foi configurada, o Spring Boot utiliza uma implementação simples de cache em memória.

Resumo da aula:

* Adição da dependência `spring-boot-starter-cache`
* Habilitação do cache com `@EnableCaching`

Essa etapa apenas prepara a infraestrutura de cache. A configuração em métodos específicos será feita nas próximas aulas.