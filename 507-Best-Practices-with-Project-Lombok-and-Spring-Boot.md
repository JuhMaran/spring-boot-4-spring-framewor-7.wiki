_Boas Práticas com Project Lombok e Spring Boot_

Neste vídeo, vamos dar uma rápida visão sobre boas práticas ao utilizar Project Lombok com Spring Boot. O Project Lombok é uma biblioteca que utiliza processamento de anotações para se integrar ao processo de compilação, gerando código-fonte antes da compilação. Isso evita que você escreva muito código cerimonial e boilerplate.

É um grande economizador de tempo. Como ele se integra ao processo de compilação, gera código-fonte real que será compilado em bytecode. Isso é muito eficiente, pois não executa nada em runtime para modificar comportamento. Não utiliza reflexão, portanto não impacta negativamente o desempenho.

O uso é extremamente eficiente. Pode adicionar alguns milissegundos ao processo de compilação, mas em runtime é altamente performático, pois trata-se de código Java nativo.

Ao utilizar Spring, há alguns pontos onde Project Lombok é bastante útil:

- **Anotar classes**: você pode adicionar `@SLF4J` às classes Spring para incluir um logger
- O Spring Boot suporta vários loggers, mas recomenda-se utilizar SLF4J (Simple Logging Facade for Java), que funciona como uma fachada para diversas bibliotecas de logging
- Por padrão, o Spring Boot utiliza Logback, mas você pode trocar a implementação sem alterar o código-fonte

### Uso de anotações

- `@Data`
    - Muito útil para POJOs
    - Gera automaticamente:
        - getters
        - setters
        - `toString()`
        - `equals()`
        - `hashCode()`

⚠️ **Atenção em entidades com relacionamentos bidirecionais**
O uso de `@Data` pode causar loops infinitos em métodos como `toString()`, `equals()` e `hashCode()`, devido às referências cíclicas entre entidades.

- `@Builder`
    - Forma fluente e elegante de criar objetos
    - Pode se tornar complexo com herança e polimorfismo
    - Funciona bem em POJOs simples
- `@RequiredArgsConstructor`
    - Ideal para injeção de dependência baseada em construtor
    - Ao declarar propriedades `final`, elas são automaticamente incluídas no construtor

### Integração com MapStruct

- Combinar Lombok com MapStruct é uma boa prática para conversão de tipos
- Se builders estiverem definidos, o MapStruct os utilizará automaticamente em vez de getters/setters

### Considerações adicionais

- Em projetos mais complexos, especialmente com herança, o uso de builders pode exigir ajustes
- Em entidades com relacionamento bidirecional, prefira usar `@Getter` e `@Setter` ao invés de `@Data`
- Lombok é um projeto robusto com muitos recursos adicionais

### Boas Práticas com Project Lombok

- **O que é Project Lombok?**
    - Biblioteca que utiliza processamento de anotações para gerar código antes da compilação, reduzindo código boilerplate
- Usar `@SLF4J` para adicionar logger às classes
- Usar `@Data` em POJOs (com cautela em entidades com relacionamento bidirecional)
- Usar `@Builder` em POJOs e entidades (atenção com herança)
- Usar `@RequiredArgsConstructor` para injeção de dependência via construtor
- Combinar Lombok com MapStruct para conversões de tipo