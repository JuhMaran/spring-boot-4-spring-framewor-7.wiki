## Enum: `SMALLINT` vs `STRING`

No Spring Boot (JPA/Hibernate), a escolha entre persistir um `Enum` como um valor numérico (`SMALLINT`) ou textual (`STRING`) depende de um compromisso entre **eficiência** e **manutenibilidade**.

### 1. SMALLINT (`EnumType.ORDINAL`)

Mapeado pela anotação `@Enumerated(EnumType.ORDINAL)`, o Hibernate salva a posição (índice 0, 1, 2...) do item no banco de dados.

#### Vantagens

* **Performance:** Consome menos espaço em disco e memória (geralmente 2 bytes para `SMALLINT`), o que torna a indexação e as leituras mais rápidas.
* **Comparação:** Consultas numéricas são ligeiramente mais rápidas para o processador do banco de dados.

#### Desvantagens (Risco Crítico)

* **Fragilidade:** Se você alterar a ordem dos itens no Java ou inserir um novo item no meio da lista, a correspondência com os dados já salvos no banco será quebrada.
* **Legibilidade:** Ao abrir o banco de dados diretamente, você verá apenas números (ex: `1`, `2`), tornando difícil entender o status sem consultar o código-fonte.

### 2. STRING (`EnumType.STRING`)

Mapeado pela anotação `@Enumerated(EnumType.STRING)`, salva o nome exato da constante (ex: "ATIVO", "PENDENTE").

#### Vantagens

* **Manutenibilidade:** Você pode adicionar novos valores em qualquer posição do Enum ou reordená-los sem corromper os dados existentes.
* **Clareza:** O banco de dados é autoexplicativo, facilitando o trabalho de DBAs ou auditorias manuais.

#### Desvantagens

* **Espaço:** Ocupa mais espaço físico (`VARCHAR`), o que pode impactar o desempenho em tabelas com milhões de registros.
* **Refatoração:** Renomear a constante no código Java exigirá um script de migração no banco de dados para atualizar as strings antigas.

### Comparação

| Característica     | SMALLINT (ORDINAL)              | STRING (STRING)                     |
|:-------------------|:--------------------------------|:------------------------------------|
| Performance        | Alta (mais compacto)            | Menor (depende do tamanho do texto) |
| Segurança          | Baixa (quebra se mudar a ordem) | Alta (ordem não importa)            |
| Legibilidade no DB | Ruim (apenas números)           | Excelente (texto claro)             |
| Flexibilidade      | Risco ao inserir itens no meio  | Livre para novos itens              |

### Recomendação

* **Use STRING** na maioria dos sistemas empresariais. A segurança contra erros de reordenação e a facilidade de leitura no banco de dados superam o ganho marginal de performance em quase todos os casos.
* **Use SMALLINT**  apenas em sistemas de altíssima escala onde cada byte economizado é crítico para o custo de armazenamento e velocidade de varredura (ex: logs massivos ou IoT).

## `@JdbcTypeCode(SqlTypes.SMALLINT)` vs `@Enumerated(EnumType.STRING)`

Em JPA/Hibernate, existem duas abordagens principais para persistir enums.

Usando `@Enumerated(EnumType.STRING)`, o valor salvo no banco é o nome do enum, o que traz maior legibilidade, menor acoplamento e segurança contra mudanças na ordem dos enums.

Já com `@JdbcTypeCode(SqlTypes.SMALLINT)`, estamos controlando o tipo no nível do JDBC, geralmente persistindo como valor numérico, o que pode trazer ganho de performance e economia de espaço, mas aumenta o acoplamento com a ordem do enum e pode causar corrupção de dados caso a enumeração seja alterada.

Em sistemas reais, a prática recomendada é usar `EnumType.STRING` por segurança e manutenção. Em cenários específicos de alta performance, eu optaria por um `AttributeConverter`, para ter controle total do mapeamento sem depender do ordinal.

Se precisar otimizar, podemos mapear explicitamente um código estável no enum ou até um código numérico controlado, evitando dependência da posição.

**Código String (mais comum)**

```java
package com.juhmaran.brewery.enums;

import lombok.Getter;
import lombok.RequiredArgsConstructor;

import java.util.Arrays;

@Getter
@RequiredArgsConstructor
public enum BeerStyle {

  IPA("IPA"),
  LAGER("LAGER"),
  STOUT("STOUT"),
  PILSNER("PILSNER");

  private final String code;

  public static BeerStyle fromCode(String code) {
    return Arrays.stream(values())
      .filter(e -> e.code.equals(code))
      .findFirst()
      .orElseThrow(() -> new IllegalArgumentException("Invalid BeerStyle code: " + code));
  }
}
```

**Código numérico controlado (otimizado)**

```java
package com.juhmaran.brewery.enums;

import lombok.Getter;
import lombok.RequiredArgsConstructor;

import java.util.Arrays;

@Getter
@RequiredArgsConstructor
public enum BeerStyle {

  IPA(1),
  LAGER(2),
  STOUT(3),
  PILSNER(4);

  private final int code;

  public static BeerStyle fromCode(int code) {
    return Arrays.stream(values())
      .filter(e -> e.code == code)
      .findFirst()
      .orElseThrow(() -> new IllegalArgumentException("Invalid BeerStyle code: " + code));
  }
}
```

### `AttributeConverter` (JPA)

**Converter para String**

```java
package com.juhmaran.brewery.converters;

import com.juhmaran.brewery.enums.BeerStyle;
import jakarta.persistence.AttributeConverter;
import jakarta.persistence.Converter;

@Converter(autoApply = false)
public class BeerStyleConverter implements AttributeConverter<BeerStyle, String> {

  @Override
  public String convertToDatabaseColumn(BeerStyle attribute) {
    return attribute != null ? attribute.getCode() : null;
  }

  @Override
  public BeerStyle convertToEntityAttribute(String dbData) {
    return dbData != null ? BeerStyle.fromCode(dbData) : null;
  }
}
```

**Converter para Integer (otimizado)**

```java
package com.juhmaran.brewery.converters;

import com.juhmaran.brewery.enums.BeerStyle;
import jakarta.persistence.AttributeConverter;
import jakarta.persistence.Converter;

@Converter(autoApply = false)
public class BeerStyleConverter implements AttributeConverter<BeerStyle, Integer> {

  @Override
  public Integer convertToDatabaseColumn(BeerStyle attribute) {
    return attribute != null ? attribute.getCode() : null;
  }

  @Override
  public BeerStyle convertToEntityAttribute(Integer dbData) {
    return dbData != null ? BeerStyle.fromCode(dbData) : null;
  }
}
```

### Uso na Entidade

```java
package com.juhmaran.brewery.entities;

import com.juhmaran.brewery.converters.BeerStyleConverter;
import com.juhmaran.brewery.enums.BeerStyle;
import jakarta.persistence.*;
import lombok.*;

import java.util.UUID;

@Getter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@Entity
@Table(name = "beers")
public class Beer {

  @Id
  private UUID id;

  @Column(nullable = false)
  @Convert(converter = BeerStyleConverter.class)
  private BeerStyle beerStyle;
}
```

### Script SQL (Flyway)

**Para String**

```sql
beer_style VARCHAR(20) NOT NULL
```

**Para Integer**

```sql
beer_style SMALLINT NOT NULL
```

### Comparação Final

| Abordagem | Segurança    | Performance | Controle    |
| --------- | ------------ | ----------- | ----------- |
| ORDINAL   | ❌ baixa      | ✅ alta      | ❌ nenhuma   |
| STRING    | ✅ alta       | ⚠️ média    | ❌ limitada  |
| CONVERTER | ✅ **máxima** | ✅ **alta**  | ✅ **total** |

## Por que usar `BeerCategory` ao invés de `@ManyToMany`

Apesar do `@ManyToMany` ser mais simples, ele não é recomendado para sistemas reais mais complexos.

Prefiro modelar explicitamente a tabela de junção como uma entidade, como `BeerCategory`, porque isso transforma o relacionamento em um conceito de domínio, além de permitir maior controle.

### Vantagens

- Permite adicionar atributos no relacionamento (ex: data, prioridade, auditoria);
- Melhora o controle de consistência e cascata;
- Evita comportamentos implícitos do Hibernate difíceis de debugar;
- Fica mais alinhado com DDD e Clean Architecture.

Além disso, o `@ManyToMany` cria um acoplamento forte com o ORM, enquanto a entidade intermediária deixa o modelo mais explícito e evolutivo.

Em projetos mais robustos, podemos evitar completamente `@ManyToMany`, porque ele dificulta evolução do modelo e pode gerar problemas de performance e manutenção. A entidade intermediária deixa o domínio mais claro e preparado para mudanças futuras.






