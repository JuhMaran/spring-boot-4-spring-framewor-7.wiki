## 351. Criando o Projeto Spring Cloud Gateway

Nesta aula, vamos criar um novo projeto que será utilizado para trabalhar com **Spring Cloud Gateway**. Para isso, será utilizada a IDE **IntelliJ IDEA**.

O primeiro passo é criar um novo projeto utilizando o **Spring Initializr**. Durante a criação, definimos algumas configurações básicas do projeto:

* Linguagem: **Java**
* Ferramenta de build: **Maven**
* `groupId`: `guru.springframework`
* `artifactId`: `spring-6-gateway`
* Versão do Java: **17 ou superior**

Após conferir essas configurações, seguimos para a próxima etapa.

### Dependências do Projeto

Para este projeto, precisamos adicionar apenas **uma dependência principal**, que é a dependência do **Spring Cloud Gateway**.

Embora o **Spring Cloud Gateway** ofereça muitas funcionalidades e capacidades avançadas, nesta seção do curso iremos implementar uma solução relativamente simples. O objetivo será criar um projeto leve contendo basicamente **configuração de rotas**, responsável por direcionar requisições para os serviços da infraestrutura construída ao longo do curso.

Portanto, neste momento adicionamos apenas a dependência necessária para o **Gateway** e então finalizamos a criação do projeto.

Após a criação, o Maven inicia automaticamente o download das dependências necessárias.

## Análise do `pom.xml`

Após a criação do projeto, é importante analisar o arquivo `pom.xml`, pois nele existem algumas configurações relevantes.

Um dos pontos mais importantes é a definição da **versão do Spring Cloud**. No exemplo apresentado na aula, a versão utilizada é:

```
2022.0.0
```

Essa definição é importante porque as dependências do **Spring Cloud** podem se tornar bastante complexas. O Spring Cloud é composto por diversos projetos interdependentes, e a **compatibilidade entre versões** é controlada através do *Bill of Materials* (BOM) fornecido pelo próprio Spring.

Nesta seção do curso, estamos apenas **introduzindo o uso do Spring Cloud**, portanto utilizaremos uma configuração simples. Porém, em projetos maiores baseados em **arquitetura de microserviços**, a escolha da versão correta do Spring Cloud torna-se extremamente importante.

Outro ponto que merece atenção é a presença da dependência:

```
spring-cloud-starter-gateway
```

Essa dependência é responsável por incluir todas as bibliotecas necessárias para utilizar o **Spring Cloud Gateway**.

Além disso, todos os projetos do **Spring Cloud** utilizam o gerenciamento centralizado de dependências através do artefato:

```
spring-cloud-dependencies
```

Esse mecanismo permite garantir compatibilidade entre todos os módulos do ecossistema Spring Cloud.

Essa abordagem é um pouco diferente do que normalmente vemos em projetos tradicionais do **Spring Boot**, onde frequentemente adicionamos dependências de forma mais direta.

Por fim, também temos o plugin padrão do Maven para aplicações Spring Boot:

```
spring-boot-maven-plugin
```

Esse plugin é responsável por facilitar o **build, empacotamento e execução** da aplicação.

## Dependências Carregadas pelo Maven

Se analisarmos a árvore de dependências do Maven, veremos que o **Spring Cloud Gateway** adiciona automaticamente algumas dependências adicionais.

Uma das mais importantes é o **Spring WebFlux**.

O **Spring Cloud Gateway** é construído sobre o **Spring WebFlux**, que utiliza um modelo **reativo e não bloqueante** para processamento de requisições HTTP.

Isso significa que, internamente, o Gateway utiliza programação reativa para lidar com alto volume de requisições de forma eficiente.

Portanto, ao expandirmos as dependências do Maven, veremos algo semelhante a:

* `spring-boot-starter-webflux`
* `spring-cloud-gateway-server`

Ou seja:

```
Spring Cloud Gateway
        ↓
Spring WebFlux
        ↓
Infraestrutura reativa do Spring
```

## Papel do Spring Cloud Gateway na Arquitetura

O **Spring Cloud Gateway** atua como um **API Gateway**, responsável por receber requisições externas e encaminhá-las para os serviços corretos dentro da infraestrutura.

Podemos representar esse fluxo da seguinte forma:

```mermaid
flowchart LR
    Client[Client / Browser] --> Gateway[Spring Cloud Gateway]
    Gateway --> Service1[Microservice A]
    Gateway --> Service2[Microservice B]
    Gateway --> Service3[Microservice C]
```

Nesse modelo:

* O **cliente não acessa diretamente os microserviços**
* Todas as requisições passam primeiro pelo **Gateway**
* O **Gateway decide para qual serviço encaminhar cada requisição**

Essa abordagem traz diversas vantagens arquiteturais:

* Centralização do roteamento
* Controle de segurança
* Implementação de filtros
* Controle de autenticação e autorização
* Rate limiting
* Logging centralizado

Nesta seção do curso, utilizaremos o Gateway principalmente para **configurar rotas** que encaminharão requisições para os serviços criados anteriormente.

Nos próximos vídeos, começaremos a configurar o **Spring Cloud Gateway** para realizar o **roteamento das requisições HTTP** para a infraestrutura construída ao longo do curso.

## Nota de Atualização de Versões

O instrutor utiliza as seguintes versões:

* `Spring Boot 3.x`
* `Spring Framework 6`
* `Java 17/21`
* `spring-cloud-starter-gateway`

Na implementação atualizada utilizada neste material, o ambiente tecnológico é:

* `Spring Boot 4.0.3`
* `Spring Framework 7`
* `Java SE 25 LTS`
* `Spring Cloud 2025.1.0`

Uma mudança importante nas versões mais recentes do **Spring Cloud Gateway** é a utilização do artefato:

```
spring-cloud-starter-gateway-server-webmvc
```

Essa dependência indica suporte ao **modelo baseado em Spring MVC**, enquanto versões anteriores utilizavam predominantemente **WebFlux**.

Essa alteração faz parte da evolução do ecossistema Spring Cloud, permitindo maior flexibilidade entre modelos **reativos** e **baseados em servlet**.

Apesar dessa diferença de implementação, o **conceito arquitetural do API Gateway e o mecanismo de roteamento permanecem os mesmos**.








