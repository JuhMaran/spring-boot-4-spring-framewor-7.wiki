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
460. [Creating a Docker Image with Maven](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/460-Creating-a-Docker-Image-with-Maven)
461. [Running Images with Docker](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/461-Running-Images-with-Docker)
462. [Running Auth Server](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/462-Running-Auth-Server)
463. [Spring Configuration for Docker](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/463-Spring-Configuration-for-Docker)
464. [Update Gateway Routs and Security](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/464-Update-Gateway-Routs-and-Security)
465. [Running Gateway in Docker](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/465-Running-Gateway-in-Docker)
466. [Running RestMVC in Docker](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/466-Running-RestMVC-in-Docker)
467. [Running MySQL in Docker](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/467-Running-MySQL-in-Docker)
468. [Running RestMVC Container with MySQL](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/468-Running-RestMVC-Container-with-MySQL)
469. [Running Reactive Container](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/469-Running-Reactive-Container)
470. [Running Reactive Mongo](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/470-Running-Reactive-Mongo)
471. [Environment Clean Up](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/471-Environment-Clean-Up)

### Assignment

45. [Assignment 45: Build Docker Images](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/Assignment-45)