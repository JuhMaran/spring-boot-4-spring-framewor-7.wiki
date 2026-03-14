## 17. Utilizando JPA Entities para Persistência de Dados

Nesta aula vamos começar a construir a **camada de persistência da aplicação**.

Utilizaremos:

* **JPA (Java Persistence API)**

Nesta seção avançaremos rapidamente. Mais adiante no curso, voltaremos ao JPA com muito mais profundidade.

---

## Criando o pacote domain

Primeiro criamos um pacote chamado:

```text
domain
```

Esse pacote normalmente contém as **JPA entities da aplicação**.

---

## Criando as entidades

Criaremos duas entidades clássicas usadas em exemplos de programação orientada a objetos:

* `Author`
* `Book`

---

### Classe Author

Campos:

```java
private String firstName;
private String lastName;
```

Também precisamos de um campo identificador:

```java
private Long id;
```

Esse campo será usado como **chave primária no banco de dados**.

---

### Annotation `@Entity`

Marcamos a classe com:

```java
@Entity
```

Essa annotation da especificação **Jakarta Persistence** informa que a classe é uma **entidade JPA**.

---

### Annotation `@Id`

Define o campo que será a **chave primária**.

```java
@Id
```

---

### Annotation `@GeneratedValue`

Define que o ID será **gerado automaticamente pelo banco**.

```java
@GeneratedValue(strategy = GenerationType.AUTO)
```

---

### Classe Book

A classe `Book` terá os campos:

```java
private String title;
private String isbn;
```

Também terá:

```java
@Id
@GeneratedValue(strategy = GenerationType.AUTO)
private Long id;
```

---

### Getters e Setters

Como os campos são privados, precisamos gerar:

* getters
* setters

Esses métodos permitem que frameworks como **Hibernate** manipulem os dados da entidade.

---

### Resultado

Neste ponto temos dois **POJOs**:

* `Author`
* `Book`

Ambos configurados como **JPA entities**, mas **ainda sem relacionamento entre eles**.