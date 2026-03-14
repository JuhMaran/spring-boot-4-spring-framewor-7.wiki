## 20. Como Determinar Igualdade no Hibernate

Ao trabalhar com **JPA Entities**, é uma boa prática implementar os métodos:

```java
equals()
hashCode()
```

Isso é importante porque o **Hibernate usa esses métodos internamente** para comparar entidades.

---

## Estratégias de comparação

Existem duas abordagens comuns:

1. Comparar apenas o **ID**
2. Comparar **todas as propriedades da entidade**

A escolha depende do caso de uso.

Neste curso utilizaremos a estratégia:

```
comparação pelo ID
```

Ou seja:

Se duas entidades possuem o **mesmo ID**, elas são consideradas iguais.

---

## Gerando equals e hashCode no IntelliJ

No IntelliJ:

```
Generate → equals() and hashCode()
```

Selecionamos apenas o campo:

```
id
```

---

## Implementando toString()

Também podemos gerar:

```java
toString()
```

Isso facilita o debug, pois permite visualizar o conteúdo da entidade.

Exemplo de saída:

```bash
Author{id=1, firstName='Eric', lastName='Evans'}
```
