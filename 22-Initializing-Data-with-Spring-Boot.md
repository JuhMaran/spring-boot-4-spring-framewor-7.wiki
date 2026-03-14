## 22. Inicializando Dados com Spring Boot

Agora vamos popular o banco de dados **quando a aplicação iniciar**.

Lembre-se:

Estamos usando **H2 in-memory database**, que é recriado sempre que a aplicação inicia.

---

## Pacote bootstrap

Criamos o pacote:

```
bootstrap
```

E a classe:

```
BootstrapData
```

---

## Annotation @Component

Marcamos a classe com:

```java
@Component
```

Isso faz com que o Spring registre essa classe como **Spring Bean**.

---

## Interface CommandLineRunner

A classe implementa:

```java
CommandLineRunner
```

Isso significa que o método:

```java
run()
```

será executado **quando a aplicação iniciar**.

---

## Injeção de dependência

Declaramos:

```java
private final AuthorRepository authorRepository;
private final BookRepository bookRepository;
```

E criamos um **constructor**.

O Spring automaticamente faz o **autowiring** dessas dependências.

---

## Criando dados iniciais

Criamos dois autores:

* Eric Evans
* Rod Johnson

E dois livros:

* *Domain Driven Design*
* *J2EE Development without EJB*

---

## Salvando entidades

```java
authorRepository.save(author)
bookRepository.save(book)
```

Após salvar, o objeto retornado já possui o **ID gerado pelo banco H2**.

---

## Criando relacionamento

Associamos:

* Eric Evans → Domain Driven Design
* Rod Johnson → J2EE Development without EJB

---

## Problema de NullPointerException

Inicialmente ocorre um erro:

```
NullPointerException
```

Isso acontece porque o `Set` não foi inicializado.

---

## Solução

Inicializar os sets:

```java
private Set<Book> books = new HashSet<>();
private Set<Author> authors = new HashSet<>();
```

---

## Persistindo a associação

Depois de criar o relacionamento é necessário **salvar novamente as entidades**:

```java
authorRepository.save(eric)
authorRepository.save(rod)
```

Caso contrário, a associação não será persistida.

---

## Resultado final

Ao iniciar a aplicação veremos no console:

```bash
Author Count: 2
Book Count: 2
```

Agora temos:

* **2 autores**
* **2 livros**
* **relacionamentos persistidos corretamente**

Nos próximos capítulos do curso começaremos a **adicionar testes automatizados** para evitar erros comuns como esse durante o desenvolvimento.
