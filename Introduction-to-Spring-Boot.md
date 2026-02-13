# Introdução ao Spring Boot

O **Spring Framework** é o framework Java mais popular para o desenvolvimento de aplicações *enterprise grade* — ou seja, sistemas altamente escaláveis e confiáveis. É amplamente utilizado por bancos, instituições financeiras e grandes varejistas. Estima-se que mais de 60% das empresas que utilizam Java adotem Spring.

Criado em 2003 por Rod Johnson como uma alternativa mais simples ao J2EE e ao complexo modelo baseado em EJB (conhecido na época como “inferno do XML”), o Spring trouxe uma abordagem centrada em **POJOs**, reduzindo drasticamente a complexidade e a configuração excessiva. Desde seu lançamento em 2004, tornou-se rapidamente dominante no ecossistema Java.

Ao longo dos anos, evoluiu significativamente:

* **Spring 2.5 (2007)** – Introdução das anotações
* **Spring 3.0 (2009)** – Configuração baseada em Java
* **Spring Boot 1.0 (2014)** – Simplificação radical da configuração
* **Spring 5 (2017)** – Programação reativa
* **Spring 6 e Boot 3 (2022)** – Baseados em Java 17+

Hoje, o Spring atende tanto aplicações monolíticas quanto arquiteturas modernas de microsserviços.

---

## Spring Framework vs Spring Boot

É comum haver confusão entre os dois:

### **Spring Framework**

Conjunto de bibliotecas que oferecem:

* Injeção de dependência
* Desenvolvimento web (MVC e reativo)
* Transações
* Acesso a dados
* Testes

### **Spring Boot**

Camada de automação sobre o Spring Framework:

* *Starter dependencies* (dependências curadas)
* *Auto-configuration* inteligente
* Configuração externalizada
* Logging e métricas automáticas
* *Health checks* e diagnósticos

É possível usar o Spring sem o Boot, mas não o contrário — o Boot depende do Framework.

---

## Principais Recursos do Spring Boot

* **Starters** que simplificam o gerenciamento de dependências
* **Auto-configuração** baseada no classpath (ex.: H2 configurado automaticamente)
* Configuração via arquivos e variáveis de ambiente
* Métricas, monitoramento e diagnóstico integrados

O objetivo do Spring Boot é permitir que você foque na lógica de negócio, reduzindo configuração manual.

---

## Ecossistema Spring

O Spring vai além do núcleo principal. Alguns projetos importantes incluem:

* **Spring Data** – Persistência para bancos SQL e NoSQL
* **Spring Cloud** – Ferramentas para sistemas distribuídos
* **Spring Security** – Autenticação e autorização
* **Spring Session** – Sessões distribuídas
* **Spring Integration** – Padrões de integração corporativa
* **Spring Batch** – Processamento em lote
* **Spring State Machine** – Modelagem baseada em estados

---

O Spring se consolidou como a principal plataforma para desenvolvimento backend em Java. Com o Spring Boot, tornou-se ainda mais produtivo, moderno e alinhado às arquiteturas atuais.
