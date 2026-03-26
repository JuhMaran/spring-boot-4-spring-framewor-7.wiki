_Criando uma Imagem Docker com Maven_

Vamos começar a falar sobre a execução de aplicações com Docker. Antes disso, é importante fazer uma breve revisão do que foi construído até agora no curso.

Anteriormente, configuramos:

* Gateway na porta **8080**
* Spring Auth Server na porta **9000**
* Spring MVC na porta **8081**
* Projeto WebFlux na porta **8082**
* Projeto WebFlux.fn (com MongoDB) na porta **8083**

O objetivo agora é executar todos esses projetos dentro do Docker. Para isso, seguiremos uma abordagem incremental, passo a passo.

Nesta aula, vamos focar em:

* Construir a imagem Docker do **gateway**
* Executá-la na porta **8080**

Antes de ir para o terminal, é importante destacar que utilizaremos o **Spring Boot Maven Plugin** para construir imagens Docker.

Esse plugin:

* Utiliza imagens OCI internamente
* Automatiza o processo de build da aplicação Spring Boot em uma imagem Docker
* Possui diversas opções de configuração (não abordadas integralmente neste momento)

O objetivo inicial é criar uma imagem básica para começar a trabalhar com Docker. Configurações mais avançadas serão abordadas posteriormente.

### Processo de build da imagem

No projeto `spring-7-gateway`, executamos o comando:

```bash
./mvnw clean package spring-boot:build-image
```

Esse comando realiza:

1. `clean` → limpa builds anteriores
2. `package` → gera o JAR executável
3. `spring-boot:build-image` → cria a imagem Docker

Durante a execução:

* O Maven baixa imagens base necessárias
* Utiliza buildpacks para montar a imagem
* Reutiliza camadas quando possível
* Gera e armazena a imagem localmente

Ao final, a imagem Docker estará disponível no cache local e pronta para execução.