## 21. Utilizando Spring Data Repositories

Agora vamos criar os **repositórios de persistência**.

Criamos um pacote:

```
repositories
```

---

## AuthorRepository

Criamos uma interface:

```java
public interface AuthorRepository extends CrudRepository<Author, Long> {
}
```

---

## CrudRepository

Essa interface fornece métodos prontos como:

```java
save()
saveAll()
findById()
findAll()
count()
delete()
deleteAll()
```

---

## Uso de Generics

`CrudRepository<T, ID>`

* **T** → entidade
* **ID** → tipo da chave primária

Exemplo:

```java
CrudRepository<Author, Long>
```

---

## BookRepository

Da mesma forma:

```java
public interface BookRepository extends CrudRepository<Book, Long> {
}
```

---

## Implementação automática

A implementação **não precisa ser escrita manualmente**.

O **Spring Data JPA gera automaticamente a implementação em runtime**.

Esses repositórios também são registrados como **Spring Beans**.