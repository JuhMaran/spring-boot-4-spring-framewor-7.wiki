Como você pode observar, é relativamente simples gerar uma especificação **OpenAPI** a partir de um projeto **Spring Boot**. Na seção anterior, estamos gerando a especificação OpenAPI diretamente a partir do projeto, portanto ela tende a estar correta.

Entretanto, quando você estiver desenvolvendo utilizando uma especificação OpenAPI, é recomendável gerar essa especificação **independentemente do projeto Spring Boot**. Pela experiência prática, é muito fácil introduzir **breaking changes** acidentalmente. Quando a especificação OpenAPI é gerada diretamente do projeto Spring Boot, ela sempre refletirá exatamente o estado atual do projeto, o que pode mascarar mudanças incompatíveis.

Por esse motivo, é recomendável **gerenciar a especificação OpenAPI de forma independente**. Existe bastante material sobre esse assunto, e essa abordagem geralmente resulta em uma especificação OpenAPI **mais precisa e robusta**.

Caso você deseje adicionar mais detalhes e descrições à especificação OpenAPI, isso pode ser feito por meio de **annotations**. Contudo, essa abordagem rapidamente se torna problemática, pois você começa a poluir os **Spring Boot controllers** com diversas anotações de documentação. Do ponto de vista de organização e legibilidade, essa abordagem tende a deixar o código visualmente poluído.

A especificação OpenAPI possui suporte a **Rich Markdown**, permitindo gerar documentações de API bastante sofisticadas. Esse assunto não será abordado aqui. Entretanto, quando a especificação OpenAPI é criada **independentemente do projeto Spring Boot**, existem ferramentas que podem ser integradas aos testes para validar se a especificação realmente corresponde ao comportamento dos **controllers do Spring Boot**.

Nesta seção do curso, iremos analisar o uso do **Swagger Request Validator da Atlassian**, integrando-o aos testes com **RestAssured**. Utilizaremos esses testes para validar se a especificação OpenAPI realmente corresponde ao comportamento da API.

Após esta seção, também veremos uma introdução ao **Spring AI**.

O **Spring AI** é um projeto recente do ecossistema Spring que permite trabalhar com **Large Language Models (LLMs)**. Com ele, podemos integrar recursos de **Inteligência Artificial** às nossas aplicações, interagindo com serviços como o **OpenAI**, enviando **prompts** e recebendo respostas do modelo.

Este projeto ainda está em estágio inicial, portanto será apenas uma introdução rápida para demonstrar como realizar essa integração.

Fluxo das próximas aulas:

OpenAPI com Spring Boot → Validação OpenAPI com RestAssured → Introdução ao Spring AI → Spring `RestClient`