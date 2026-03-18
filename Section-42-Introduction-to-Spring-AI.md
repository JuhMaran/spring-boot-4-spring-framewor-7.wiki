383. [Introduction](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/383-Introduction)
384. [Types of Artificial Intelligence](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/384-Types-of-Artificial-Intelligence)
385. [Introduction to Large Language Models (LLMs)](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/385-Introduction-to-Large-Language-Models)
386. [Get your OpenAI API Keys](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/386-and-389-Get-your-OpenAI-API-Keys)
387. [Overview of OpenAI](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/387-Overview-of-OpenAI)
388. [Setting up your Development Environment for Spring AI](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/388-Setting-up-your-Development-Environment-for-Spring-AI)
389. [Get your OpenAI API Keys](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/386-and-389-Get-your-OpenAI-API-Keys)
390. [Create New Spring Boot Project](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/390-Create-New-Spring-Boot-Project)
391. [Configure OpenAI API Keys](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/391-Configure-OpenAI-API-Keys)
392. [Add OpenAI Service](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/392-Add-OpenAI-Service)
393. [Exploring LLM Capabilities](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/393-Exploring-LLM-Capabilities)
394. [Create Spring MVC Controller](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/394-Create-Spring-MVC-Controller)
395. [Test Controller with Postman](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/395-Test-Controller-with-Postman)
396. [Using Prompt Templates](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/396-Using-Prompt-Templates)
397. [Directing OpenAI to format the Response](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/397-Directing-OpenAI-to-format-the-Response)
398. [Directing OpenAI to Respond with JSON](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/398-Directing-OpenAI-to-Respond-with-JSON)
399. [Binding OpenAI Response with JSON Schema](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/399-Binding-OpenAI-Response-with-JSON-Schema)
400. [OpenAI Response Meta Data](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/400-OpenAI-Response-Meta-Data)

---

## Tecnologias

- **Spring Framework 7**
- **Spring Boot 4.0.3**
- **Java 25**
- **Spring Web MVC (Web)**
- **OpenAI (AI) 2.0.0-M2**

---

## Notas de Atualização (Versões Recentes)

* `BeanOutputParser` foi descontinuado
  → utilizar `BeanOutputConverter`

* Atualização do Jackson:

| Versão    | Import                  |
| --------- | ----------------------- |
| Jackson 2 | `com.fasterxml.jackson` |
| Jackson 3 | `tools.jackson`         |

* Mudanças relevantes:

```java
jsonNode.get("answer").asText(); // deprecated
jsonNode.get("answer").asString(); // correto
```

* Exception atual:
  * `JacksonException`

### Versões atualizadas compatíveis

* Spring Boot: `4.1.0-SNAPSHOT`
* Spring AI: `2.0.0-M3`
* Jackson: `3.1.0`

Essas versões resolvem problemas de compatibilidade e vulnerabilidades presentes nas versões anteriores.

---

## Meu Ambiente

* 32GB RAM
* Windows 11
* Java 25
* Spring Framework 7
* Spring Boot 4
* JDK instalado
* Maven 3.9.0
* GitHub configurado
* API Key do OpenAI gerada