Ok. Isso conclui a seção sobre `Spring RestClient`. Esta é uma adição muito interessante ao ecossistema do Spring. É bastante agradável de utilizar. Estou tentando adotá-lo cada vez mais. Estou bastante confortável utilizando `RestTemplate`, pois estou muito acostumado com ele, então às vezes esqueço que ele ainda está presente onde já o utilizei. Ele funciona muito bem.

Como você viu, o estilo fluente é muito agradável de trabalhar e, novamente, ele ainda é construído sobre o `Spring RestTemplate`. Trata-se apenas de uma API diferente que podemos utilizar para acessar essa biblioteca.

Agora, nesta seção do curso, vamos analisar o `Spring Boot Actuator`. Esses são os chamados recursos *production ready* do Spring. O `Spring Boot Actuator` nos fornece uma variedade de ferramentas que podemos utilizar para monitorar nossas aplicações em tempo de execução.

Um dos pontos mais importantes, especialmente ao trabalhar com `Docker` e `Kubernetes`, é possuir um *health readiness probe*, que permite ao sistema de gerenciamento de containers saber que sua aplicação está em execução.

Portanto, há diversos recursos úteis disponíveis no `Spring Boot Actuator`, e vamos explorá-los nesta seção do curso.

Na próxima seção, entraremos em *request logging*, que é algo tradicionalmente complexo de implementar. Também estou bastante animado para abordar *Spring Caching*, que pode melhorar significativamente o desempenho das aplicações.

Mas primeiro, vamos focar no `Spring Boot Actuator` e começar a explorar os recursos *production ready* do Spring Boot.

**Fluxo do curso:**
`Spring RestClient → Spring Boot Actuator → Request Logging → Spring Caching`