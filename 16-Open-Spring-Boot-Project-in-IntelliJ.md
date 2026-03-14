## 16. Abrindo um Projeto Spring Boot no IntelliJ

Na aula anterior, fizemos o download de um arquivo **ZIP** a partir do site **[start.spring.io](http://start.spring.io/)** contendo um projeto Spring Boot com algumas bibliotecas selecionadas.

Agora, o próximo passo é **abrir esse projeto no IntelliJ IDEA**.

### Abrindo o projeto

No IntelliJ:

1. Vá em **File → Open**.
2. Navegue até o diretório onde o projeto foi extraído.
3. Selecione a pasta do projeto (por exemplo: `spring-6-webapp`).
4. Clique em **Open**.

O IntelliJ detectará automaticamente o arquivo **pom.xml** e reconhecerá que se trata de um **projeto Maven**, carregando todas as dependências.

Durante esse processo, o IntelliJ também detecta o **Maven Wrapper**, garantindo que o projeto possa ser compilado mesmo sem uma instalação local do Maven.

---

### Arquivos no GitHub

Os arquivos aparecem em vermelho no IntelliJ porque ainda **não foram commitados no repositório Git**.

O código do curso será disponibilizado no GitHub para referência:

* [https://github.com/springframeworkguru/spring-7-webapp](https://github.com/springframeworkguru/spring-7-webapp)

Nos recursos da aula haverá um link direto para o repositório.

---

### Estrutura padrão de diretórios Maven

O Spring Boot segue a **estrutura padrão definida pelo Apache Maven**:

Apache Maven

Essa estrutura se tornou um **padrão da indústria para projetos Java**.

Antes disso, cada projeto organizava seus diretórios de maneira diferente, o que dificultava padronização.

A estrutura principal é:

```text
src
 ├─ main
 │   ├─ java
 │   └─ resources
 └─ test
     ├─ java
     └─ resources
```

### src/main/java

Contém **o código-fonte da aplicação**.

### src/main/resources

Contém arquivos de recursos, como:

* arquivos `.properties`
* arquivos `.yml`
* configurações
* templates
* outros recursos não-Java

### src/test/java

Contém **classes de testes unitários**.

### src/test/resources

Recursos utilizados durante testes.

---

### Arquivo pom.xml

O arquivo **pom.xml** contém:

* dependências
* plugins de build
* metadados do projeto

No projeto gerado pelo Spring Initializer podemos ver que ele herda dependências de:

```text
spring-boot-starter-parent
```

Isso permite usar **curated dependencies**, definidas pela equipe do Spring.

---

### Dependências do projeto

Entre as dependências incluídas estão:

* **spring-boot-starter-web**
* **spring-boot-starter-data-jpa**
* **H2 database**

O starter web traz diversas dependências automaticamente, como:

* Spring Core
* Spring Beans
* Spring Web
* Spring Web MVC
* Jackson (para JSON)
* Tomcat embutido

Antes do Spring Boot, o desenvolvedor precisava **gerenciar manualmente todas essas dependências**.

Com Spring Boot, basta adicionar o **starter**, que traz o conjunto correto de bibliotecas e versões compatíveis.

---

### Dependências de testes

O projeto também inclui automaticamente:

```text
spring-boot-starter-test
```

Esse starter inclui:

* **JUnit 5**
* **Mockito**
* **Spring Test**
* bibliotecas para assertions

Isso fornece um ambiente completo para **testes unitários e de integração**.

---

### Classe principal da aplicação

O projeto inclui uma **classe principal**, que será o ponto de entrada da aplicação Spring Boot.

Essa classe contém a annotation:

```java
@SpringBootApplication
```

Ela inicializa:

* o contexto Spring
* a auto-configuração
* o servidor web embutido

---

### Teste padrão

O projeto também inclui um teste simples anotado com:

```java
@SpringBootTest
```

Esse teste apenas verifica se **a aplicação consegue iniciar corretamente**.

Se houver algum erro de configuração, o teste falhará.

---

### Diretórios ausentes no GitHub

Um detalhe importante ao usar GitHub:

Se um diretório estiver **vazio**, ele **não será versionado pelo Git**.

Por isso, ao clonar o projeto do GitHub, talvez os diretórios abaixo não existam:

```text
src/main/resources/static
src/main/resources/templates
```

Caso sejam necessários, eles devem ser **criados manualmente**.

Esses diretórios são usados para:

* **static** → recursos estáticos (JS, CSS, imagens)
* **templates** → templates HTML (ex.: Thymeleaf)
