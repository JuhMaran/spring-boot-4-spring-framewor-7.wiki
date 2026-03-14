## 15. Usando o Spring Initializer para Criar um Novo Projeto

No site:

```url
https://start.spring.io
```

Podemos gerar um **projeto Spring Boot pré-configurado**.

Esse site permite:

* escolher dependências
* definir configurações
* baixar um projeto pronto.

---

### Configurações do Projeto

Selecionaremos:

* **Project:** Maven
* **Language:** Java
* **Spring Boot:** 4.x ou superior
* **Packaging:** Jar
* **Java:** 25

---

### Dependências

Adicionaremos:

* **Spring Web**
* **Spring Data JPA**
* **H2 Database**

Essas dependências incluirão automaticamente:

* `spring-boot-starter-web`
* `spring-boot-starter-data-jpa`
* dependência do H2
* dependências de testes

---

### Spring Boot Maven Plugin

O projeto também inclui o:

```text
spring-boot-maven-plugin
```

Ele será responsável por gerar um **fat jar** contendo todas as dependências da aplicação.

---

### Gerando o Projeto

Após configurar:

1. Clique em **Generate**
2. Baixe o arquivo **ZIP**
3. Extraia no diretório de trabalho
4. Abra o projeto em sua IDE (por exemplo, **IntelliJ IDEA**)

---

A partir desse ponto, começaremos a **evoluir esse projeto ao longo do curso**, adicionando cada componente da aplicação até termos uma **aplicação web completa com Spring Boot**.
