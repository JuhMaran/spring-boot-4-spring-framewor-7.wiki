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