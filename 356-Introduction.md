Como foi possível observar nas aulas anteriores, trabalhar com **Spring Cloud Gateway** é bastante simples. Trata-se de um dos projetos mais utilizados no ecossistema Spring e é frequentemente empregado em arquiteturas de microsserviços. Ele é especialmente conveniente em projetos menores ou em cenários onde diversos serviços precisam ser expostos através de um único ponto de entrada.

Um exemplo comum é a execução de múltiplos serviços utilizando **Docker Compose**, onde o **API Gateway** pode atuar como um endpoint único que expõe todos os serviços da aplicação. Posteriormente no curso será demonstrado exatamente esse cenário.

Antes disso, é necessário compreender o processo de **build** das aplicações.

O **Spring Boot** oferece suporte nativo a dois principais sistemas de build:

* **Maven**
* **Gradle**

Ambos possuem funcionalidades muito semelhantes. Nesta seção do curso, o foco será o **Spring Boot Maven Plugin**.

Esse plugin oferece diversas capacidades importantes para o processo de build de aplicações Spring Boot. Uma das funções principais é **compilar aplicações Spring Boot e empacotá-las em um artefato conhecido como *fat jar***.

Um **fat jar** é um arquivo `.jar` executável que contém:

* o código compilado da aplicação
* todas as dependências necessárias para sua execução

Esse modelo simplifica significativamente o processo de deploy.

Historicamente, aplicações Java precisavam ser empacotadas e implantadas em **servidores de aplicação** (application servers) como:

* Tomcat
* WebLogic
* WebSphere
* JBoss

Com o modelo de **executável autônomo do Spring Boot**, a aplicação pode ser executada diretamente com:

```bash
java -jar application.jar
```

Isso elimina grande parte da complexidade que existia no deploy de aplicações Java tradicionais.

Nas próximas seções do curso serão abordados:

1. **Spring Boot Maven Plugin**
2. **Spring Boot Gradle Plugin**
3. **OpenAPI com Spring Boot**