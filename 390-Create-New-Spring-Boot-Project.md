Neste vídeo, vamos criar um novo projeto Spring Boot para começar a trabalhar com o Spring AI.

Vou utilizar o IntelliJ, que possui integração com o `start.spring.io`. Você pode criar o projeto diretamente pelo `start.spring.io` ou através do IntelliJ.

Ao criar o projeto:

* Definimos o nome do projeto como `ai-intro`
* Utilizamos **Maven** como gerenciador de build
* Selecionamos **Java 21**

  * Embora versões mais recentes possam estar disponíveis, recomenda-se utilizar versões **LTS** para evitar problemas de compatibilidade com bibliotecas ainda não atualizadas

Em seguida:

* Definimos o pacote base (por exemplo, `guru.springframework`)
* Selecionamos as dependências necessárias

Dependências utilizadas:

* `spring-boot-starter-web`
* `spring-ai-starter-model-openai`

Observações:

* O Spring AI está em rápida evolução
* Novas integrações e recursos são adicionados frequentemente
* A integração com OpenAI é uma das mais populares atualmente

Após a criação do projeto:

* É realizada uma limpeza inicial (remoção de arquivos desnecessários)
* O projeto contém:

  * Classe principal
  * `application.properties`
  * Classe de teste básica

No `pom.xml`:

* Definimos a versão do Java (`21`)
* Utilizamos o BOM (`spring-ai-bom`) para gerenciar versões do Spring AI
* Incluímos apenas as dependências essenciais

Resumo:

* Criamos um projeto Spring Boot básico
* Adicionamos suporte ao Spring AI com OpenAI
* Estrutura inicial pronta para desenvolvimento