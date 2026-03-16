Como você pode perceber, é muito simples trabalhar com `Spring Cloud Gateway`. Este é, inclusive, um dos meus projetos favoritos dentro do ecossistema Spring, e eu o utilizo com bastante frequência. Ele é extremamente conveniente, especialmente em projetos menores.

Por exemplo, quando se deseja executar múltiplos serviços utilizando `Docker Compose`, é possível configurar um **API Gateway** como ponto único de entrada. Esse gateway expõe um único endpoint público e direciona as requisições para os diferentes serviços internos da aplicação. Posteriormente no curso veremos exatamente como implementar essa arquitetura.

Antes disso, porém, é importante compreender o processo de **build** das aplicações Spring Boot.

O `Spring Boot` oferece suporte a duas ferramentas principais de build:

* `Maven`
* `Gradle`

A funcionalidade entre essas duas ferramentas é bastante semelhante. Nesta seção do curso, o foco será especificamente o **Spring Boot Maven Plugin**.

Esse plugin oferece diversas funcionalidades úteis para o desenvolvimento de aplicações Spring Boot. Uma de suas responsabilidades principais é **compilar a aplicação Spring Boot e empacotá-la em um artefato executável**, conhecido como **fat jar**.

Um **fat jar** é um arquivo `.jar` que contém:

* O código da aplicação
* Todas as dependências necessárias

Ou seja, todas as bibliotecas utilizadas pelo projeto são incorporadas dentro de um único arquivo executável.

Esse comportamento simplifica muito o processo de distribuição e execução da aplicação, pois basta executar o arquivo `.jar` diretamente, sem a necessidade de configurar dependências externas.

Historicamente, aplicações Java precisavam ser implantadas em **servidores de aplicação**, como por exemplo:

* `Apache Tomcat`
* `JBoss`
* `WebLogic`
* `WebSphere`

Nesse modelo tradicional, era necessário empacotar a aplicação como um `.war` e implantá-la manualmente nesses servidores.

Felizmente, com o surgimento do `Spring Boot`, esse processo foi amplamente simplificado. Hoje, na maioria dos cenários, basta executar o arquivo `.jar` gerado, pois ele já inclui um **servidor web embutido** (como `Tomcat`, `Jetty` ou `Undertow`).

Muitos desenvolvedores que trabalham há mais tempo com Java certamente tiveram experiência com servidores de aplicação tradicionais. No entanto, atualmente essa abordagem é cada vez menos comum no desenvolvimento moderno com Spring Boot.

Na próxima seção do curso, veremos funcionalidades equivalentes utilizando o **Spring Boot Gradle Plugin**.

Após isso, avançaremos para o trabalho com **OpenAPI utilizando Spring Boot**, explorando como documentar e descrever APIs REST de forma padronizada.
