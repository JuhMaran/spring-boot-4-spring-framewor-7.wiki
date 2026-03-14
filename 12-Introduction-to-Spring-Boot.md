## 12. Introdução ao Spring Boot

Nesta aula, gostaria de apresentar o **Spring Framework**.

O Spring é **o framework Java mais popular para desenvolvimento de aplicações corporativas (enterprise-grade)**. Por aplicações enterprise-grade, entendemos sistemas **altamente escaláveis e confiáveis**, utilizados em grandes plataformas e sites.

Entre empresas que utilizam Java, **mais de 60% usam Spring** — provavelmente esse número é ainda maior. Em muitas pesquisas, Spring e Spring Boot são contabilizados separadamente, o que pode gerar confusão nas estatísticas.

O Spring é amplamente adotado por:

* Bancos
* Instituições financeiras
* Grandes varejistas

---

### Evolução do Spring

Historicamente, o Spring foi usado para construir **aplicações monolíticas tradicionais**, normalmente executadas em **clusters de servidores de aplicação web**, onde o Spring fornecia o backend utilizando **JSPs e outras tecnologias Java web**.

Entretanto, o framework evoluiu significativamente e hoje também é **ideal para arquiteturas modernas baseadas em microservices**.

Ele é frequentemente utilizado como **tecnologia de backend**. Quando você acessa um grande site, o navegador geralmente faz diversas chamadas para **web services no backend**, e muitas vezes esses serviços são implementados utilizando **Spring Framework**.

---

### Origem do Spring

O Spring foi criado em **2003 por Rod Johnson** como uma alternativa mais simples ao **J2EE**.

Rod Johnson escreveu o livro:

* **Expert One-on-One J2EE Design and Development**

Na época, o desenvolvimento com **EJB (Enterprise Java Beans)** era extremamente complexo, muitas vezes chamado informalmente de **“XML Hell”**, devido à enorme quantidade de configuração em XML.

Eu mesmo trabalhei com isso, e realmente era um processo **doloroso e burocrático**.

O Spring surgiu com a proposta de:

* Utilizar **POJOs (Plain Old Java Objects)**
* Simplificar drasticamente o desenvolvimento
* Reduzir a complexidade das configurações

Por isso, quando o Spring foi lançado oficialmente em **2004**, ele teve **adoção extremamente rápida pela comunidade Java**.

---

### Marcos Importantes na Evolução do Spring

**2007 — Spring Framework 2.5**

Introdução das **annotations**, hoje extremamente comuns no desenvolvimento Java.

**2009 — Aquisição pela VMware**

A empresa **SpringSource** foi adquirida pela VMware por **420 milhões de dólares**.

**2009 — Spring Framework 3.0**

Introdução da **configuração baseada em Java**, reduzindo drasticamente o uso de XML.

**2013 — Criação da Pivotal**

A VMware criou a empresa **Pivotal**, que passou a liderar o desenvolvimento do ecossistema Spring.

**2014 — Lançamento do Spring Boot 1.0**

Um grande avanço que simplificou ainda mais o desenvolvimento com Spring.

**Spring Framework 5**

Introdução de suporte avançado para **programação reativa**.

**Spring Boot 2**

Atualizações importantes para o ecossistema.

**2022 — Spring Framework 6**

* Requer **Java 17 ou superior**
* Spring Framework 5 suporta Java 8 até Java 17

Junto com ele foi lançado:

* **Spring Boot 3**, projetado para funcionar com Spring Framework 6.

---

### Diferença entre Spring Framework e Spring Boot

Existe muita confusão entre esses dois conceitos.

**Spring Framework**

É uma **coleção de bibliotecas** que fornecem funcionalidades como:

* Dependency Injection
* Gerenciamento de transações
* Desenvolvimento web
* Integração com banco de dados

Ele fornece **as ferramentas fundamentais**.

**Spring Boot**

É um **conjunto de ferramentas de automação** para aplicações Spring.

Podemos pensar nele como **um wrapper ao redor do Spring Framework**, que simplifica:

* configuração
* inicialização
* dependências
* execução da aplicação

É possível usar **Spring Framework sem Spring Boot**, embora hoje isso seja raro.

Por outro lado, **não é possível usar Spring Boot sem Spring Framework**, pois ele depende diretamente dele.

---

### Principais Componentes do Spring Framework

O Spring Framework é composto por vários módulos importantes.

#### Data Access & Integration

Inclui bibliotecas como:

* JDBC
* JMS
* gerenciamento de transações
* ORM (Object Relational Mapping)

---

#### Web

Bibliotecas para desenvolvimento web:

* Web MVC
* WebFlux
* Web Services
* WebSockets

---

#### Outros Componentes

Também inclui suporte para:

* **Aspect Oriented Programming (AOP)**
* Instrumentação
* Messaging

---

### Core Container

O núcleo do Spring inclui:

* **Spring Beans**
* **Application Context**
* **Spring Expression Language (SpEL)**

Essas ferramentas são fundamentais para a construção de aplicações.

---

### Testes

O Spring também fornece um **conjunto robusto de ferramentas para testes**, permitindo testes unitários e de integração de forma eficiente.

---

### Recursos do Spring Boot

Spring Boot oferece diversos recursos que facilitam o desenvolvimento.

#### Starter Dependencies

Dependências **pré-configuradas e curadas**.

Muitas vezes, ao adicionar uma funcionalidade, seriam necessárias várias dependências. O Spring Boot fornece **starter packages** que agrupam essas dependências.

---

#### Auto Configuration

Se o Spring Boot detectar determinadas classes no **classpath**, ele realiza **configuração automática**.

Exemplo:

Se houver **H2 database** no classpath, o Spring Boot automaticamente configura **um banco em memória**.

---

#### Externalized Configuration

Permite configuração da aplicação através de:

* arquivos
* variáveis de ambiente
* outros mecanismos

Esse sistema de configuração é **extremamente robusto**.

---

### Outros Recursos do Spring Boot

* Configuração automática de **logging**
* **métricas de performance**
* **health check endpoints**
* mensagens de erro mais detalhadas

---

### Projetos do Ecossistema Spring

Dentro do ecossistema Spring existem diversos projetos importantes.

Alguns dos principais são:

#### Spring Data

Conjunto de projetos baseados no **Repository Pattern** para persistência de dados.

Suporta:

* bancos SQL
* bancos NoSQL

---

#### Spring Cloud

Ferramentas para **sistemas distribuídos e microservices**, especialmente para deploy em cloud.

---

#### Spring Security

Projeto extremamente popular para:

* autenticação
* autorização

---

#### Spring Session

Permite **sessões distribuídas**, aumentando a escalabilidade de aplicações web.

---

#### Spring Integration

Implementa **Enterprise Integration Patterns**, amplamente usados em integração de sistemas corporativos.

---

#### Spring Batch

Ferramentas para **processamento em lote (batch processing)**.

---

#### Spring State Machine

Uma **máquina de estados open source** muito útil para modelar fluxos complexos de aplicação.