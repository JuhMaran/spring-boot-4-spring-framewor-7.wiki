_Utilizando Junie para Criar Diagramas Mermaid a Partir do Seu Projeto_

Uma tarefa comum que desenvolvedores precisam realizar é a criação de diagramas Mermaid. Eles são úteis para representar processos, fluxos de processo, relacionamentos entre entidades, entre outros. Podemos utilizar o Junie para gerar esses diagramas.

Os diagramas Mermaid são suportados por diversas plataformas. O GitHub, por exemplo, oferece suporte. Em documentações no GitHub, é possível incorporar diagramas Mermaid. Em ferramentas como Confluence (wiki corporativa), esses diagramas também podem ser utilizados.

Neste vídeo, é demonstrado como instruir o Junie a criar um diagrama Mermaid de relacionamento entre entidades.

No projeto apresentado, existe uma estrutura simples com objetos como `beer` (semelhantes a produtos), além de pedidos (`orders`), itens de pedido (`order lines`), envios (`shipments`), entre outros. O objetivo é representar os relacionamentos entre essas entidades.

Foi criado um diretório chamado `mermaid`, e um prompt foi preparado com a seguinte instrução: gerar um diagrama Mermaid com base nas entidades JPA.

O prompt executado orienta o Junie a:

- Criar ou atualizar um arquivo `erd.txt` no diretório `mermaid`
- Analisar as entidades JPA no pacote `entities`
- Gerar um diagrama Mermaid do tipo Entity Relationship Diagram (ERD)

Após a execução, o Junie:

- Identificou as entidades
- Analisou suas propriedades e relacionamentos
- Gerou o conteúdo do diagrama
- Validou e corrigiu automaticamente o resultado

O resultado pode ser utilizado em ferramentas como:

- GitHub Pages
- Confluence
- Mermaid Live Editor

⚠️ Observação:
Ao utilizar o Mermaid Live Editor, é necessário remover os *backticks* (```) do conteúdo, pois eles são usados apenas para Markdown.

### Prompt utilizado

**IntelliJ IDEA → Junie (ferramenta paga)**

```
In the directory `/mermaid`, create or update a file called erd.txt. Analyze the JPA entites in the `entities` package and create a mermaid diagram that describes the properties relationships between the JPA entities. Use a Mermaid entity relationship diagram.
```

### Plano

1. Verificar se o diretório `/mermaid` existe e criá-lo caso não exista
2. Explorar o pacote `entities` para identificar todas as entidades JPA
3. Analisar cada entidade para compreender:
    - Propriedades/campos
    - Relacionamentos entre entidades (`OneToMany`, `ManyToMany`, etc.)
    - Chaves primárias e estrangeiras
4. Criar um diagrama ERD em Mermaid no arquivo `erd.txt`
5. Verificar se o diagrama está corretamente formatado