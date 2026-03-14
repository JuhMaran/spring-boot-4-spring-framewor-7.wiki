## 18. Relacionamentos JPA – Relações entre Tabelas

Agora temos duas entidades:

* `Author`
* `Book`

Mas ainda não existe relacionamento entre elas.

---

## Tipo de relacionamento

Neste exemplo utilizaremos um relacionamento:

```java
@ManyToMany
```

Porque:

* Um **autor pode escrever vários livros**
* Um **livro pode ter vários autores**

---

## Mapeamento na entidade Author

Na classe `Author`:

```java
private Set<Book> books;
```

Usamos `Set` ao invés de `List` porque:

* `Set` não permite duplicação
* cada relacionamento deve ser único

---

## Mapeamento JPA

Adicionamos:

```java
@ManyToMany(mappedBy = "authors")
```

Isso indica que o relacionamento será **controlado pelo lado Book**.

---

## Mapeamento na entidade Book

Na classe `Book`:

```java
private Set<Author> authors;
```

E adicionamos:

```java
@ManyToMany
@JoinTable(
    name = "author_book",
    joinColumns = @JoinColumn(name = "book_id"),
    inverseJoinColumns = @JoinColumn(name = "author_id")
)
```

---

## Join Table

Como se trata de um relacionamento **Many-to-Many**, o banco de dados precisa de uma **tabela intermediária**.

Tabela:

```
author_book
```

Colunas:

```
book_id
author_id
```

Essa tabela conecta:

* autores
* livros
