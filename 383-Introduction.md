Como você pode ver, validar suas especificações de OpenAPI é muito fácil, especialmente com Rest Assured e o Atlassian Swagger Request Validator. E lembre-se: *Swagger* é o nome antigo do OpenAPI. Há alguns anos, o OpenAPI foi oficialmente renomeado de Swagger para OpenAPI, sendo este o nome preferido atualmente.

Nesta seção, começaremos a explorar o Spring AI, especificamente trabalhando com OpenAI — não confundir com OpenAPI. São conceitos diferentes, e é comum haver confusão entre os nomes.

O Spring AI é um novo e empolgante projeto do Spring. Ele é muito recente e ainda não possui uma versão de lançamento geral (GA), estando em desenvolvimento ativo. No entanto, novas funcionalidades estão sendo adicionadas rapidamente, e o projeto está amadurecendo com velocidade, tornando-se um produto utilizável para integrar aplicações Java com Large Language Models (LLMs).

Nesta seção, faremos uma introdução ao uso do Spring AI. O Spring AI oferece suporte a diversos modelos de linguagem, embeddings e outros recursos, mas aqui o foco será apenas um primeiro contato prático.

Após esta seção, analisaremos o Spring Rest Client. Anteriormente, vimos o `RestTemplate` e o `WebClient`. A partir do Spring 6.1, foi introduzido o Spring Rest Client, que utiliza uma API fluente semelhante ao WebClient, mas internamente ainda utiliza o `RestTemplate`, baseado em tecnologias *blocking* do modelo Servlet.

O Rest Client oferece uma API moderna e fluente, e também será abordado posteriormente.

Inicialmente, iremos utilizar o Spring AI para interagir com o OpenAI e obter respostas de um modelo de linguagem.

OpenAPI Validation com RestAssured → Introduction Spring AI → Spring RestClient → Spring Boot Actuator