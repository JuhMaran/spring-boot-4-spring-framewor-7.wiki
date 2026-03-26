Tudo bem. Isso conclui a seção do curso especificamente sobre Docker com Spring Boot. Nesta seção, passaremos a estudar o **Docker Compose**.

Anteriormente, vimos como criar imagens Docker. Agora, veremos como executá-las utilizando um sistema de gerenciamento. O primeiro que analisaremos é o Docker Compose, uma ferramenta bastante versátil para execução de múltiplos contêineres.

Até aqui, cada contêiner era iniciado individualmente. Agora, todas essas configurações serão transpostas para um único arquivo de composição, permitindo gerenciar tudo de forma centralizada.

Há um padrão importante que será adotado: o controle do comportamento da aplicação Spring Boot por meio de **variáveis de ambiente**. Ao implantar a imagem em um sistema de gerenciamento de contêineres — como Docker, Docker Compose ou Kubernetes — essas variáveis são definidas para tornar a aplicação consciente do seu ambiente de execução.

Esse conceito é fundamental, pois torna as aplicações **altamente portáveis**.

Diversos provedores oferecem soluções para gerenciamento de contêineres:

* Amazon
* Google Cloud
* Outros provedores de nuvem

O Docker Compose permite orquestrar múltiplos contêineres por meio de um único script, possibilitando iniciar e parar todos os serviços de forma centralizada.

Fluxo de aprendizado:

Docker with Spring Boot → Docker Compose with Spring Boot → Kubernetes with Spring Boot → Introduction to Microservices