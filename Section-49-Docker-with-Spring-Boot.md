## 457. Introduction

Ok. Isso conclui a seção sobre o uso das suas habilidades com o Spring Framework. Espero que você tenha aproveitado a série de exercícios e desafios propostos nesta parte do curso, pois o que estamos fazendo aqui é conhecido como *reinforcement learning*, onde são apresentados desafios com base no que você aprendeu anteriormente.

Pode ser que tenha passado algum tempo desde que você estudou essas seções e precisou revisitá-las para aplicar o conhecimento. Idealmente, você conseguiu fazer isso sem grandes dificuldades. Esse processo reforça o aprendizado prévio e contribui significativamente para a retenção do conteúdo, tornando o uso dessas habilidades mais natural.

Nesta nova seção do curso, vamos abordar o uso do Docker com Spring Boot. Trata-se de uma tecnologia extremamente importante, pois o Docker se tornou, na prática, o padrão (*de facto*) para o deploy de aplicações Spring Boot — e, de forma mais ampla, de diversas aplicações modernas.

O Docker oferece grande flexibilidade em tempo de execução. É possível utilizar containers e imagens Docker em diferentes plataformas, como o Google Cloud ou Cloud Foundry, entre outras soluções que gerenciam containers.

As próximas três seções do curso estão diretamente relacionadas:

* Inicialmente, vamos explorar a geração de imagens Docker utilizando ferramentas disponíveis no Spring Boot.
* Em seguida, utilizaremos as aplicações desenvolvidas ao longo do curso (aproximadamente 5 ou 6) para configurar um `docker-compose`, permitindo subir todos os serviços e fazê-los funcionar em conjunto.
* Por fim, faremos o mesmo utilizando Kubernetes, que é outro sistema de gerenciamento de containers.

Essas três abordagens se complementam:

**Uso das habilidades com Spring Framework → Docker com Spring Boot → Docker Compose com Spring Boot → Kubernetes**

Antes de avançarmos para plataformas de orquestração como Docker Compose e Kubernetes, vamos focar no uso do Docker em si, aprendendo a gerar imagens e executar nossas aplicações nesse contexto.

---

458. [Introduction to Docker](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/458-Introduction-to-Docker)
459. [Installing Docker](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/459-Installing-Docker)
460. [Creating a Docker Image with Maven](url)
461. [Running Images with Docker](url)
462. [Running Auth Server](url)
463. [Spring Configuration for Docker](url)
464. [Update Gateway Routs and Security](url)
465. [Running Gateway in Docker](url)
466. [Running RestMVC in Docker](url)
467. [Running MySQL in Docker](url)
468. [Running RestMVC Container with MySQL](url)
469. [Running Reactive Container](url)
470. [Running Reactive Mongo](url)
471. [Environment Clean Up](url)

### Assignment

45. [Assignment 45: Build Docker Images](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/Assignment-45)