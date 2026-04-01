_Documentação de API como Código_

Neste vídeo, vamos falar sobre algumas boas práticas de engenharia com Spring Boot. Especificamente, vamos abordar documentação de API como código. O que queremos fazer é seguir uma especificação para o desenvolvimento. É aí que geramos nossa especificação de API.

Primeiro, você verá muitos exemplos em que podemos gerar especificações OpenAPI a partir de controllers do Spring MVC. Existem diversas ferramentas que fazem isso para nós, porém essas especificações frequentemente carecem de riqueza. Você terá que poluir seu código com anotações para gerar essa especificação.

Outro problema é que o seu código sempre irá ditar como será sua especificação. Isso torna muito fácil introduzir, inadvertidamente, breaking changes na sua API. É algo muito fácil de acontecer.

Por isso, recomendo o desenvolvimento **spec-first** (orientado à especificação). Dessa forma, você habilita o desenvolvimento em paralelo. Se você tiver um time de front-end que precisa desenvolver com base na especificação da sua API, você pode gerar essa especificação e o time de front-end pode trabalhar em paralelo enquanto você desenvolve.

Assim, ambos os times trabalham em paralelo e se encontram no final. Desde que todos tenham implementado o que foi definido na especificação OpenAPI, o código funcionará. Isso acelera o desenvolvimento e, no fim, leva a uma melhor qualidade.

Além disso, evita breaking changes. Já vi isso acontecer várias vezes — é muito fácil acontecer quando sua especificação segue o código, quando na verdade o ideal é o código seguir a especificação.

Portanto, trata-se de uma mudança de mentalidade: queremos tratar a documentação de API como código, seguindo as mesmas boas práticas aplicadas ao desenvolvimento de software.

Assim como código-fonte, você pode dividir sua especificação OpenAPI em componentes reutilizáveis e gerenciáveis por meio de referências de arquivos. Já vi especificações crescerem para mais de 15.000 linhas em um único arquivo — isso não é sustentável.

Por isso, divida em componentes reutilizáveis e gerenciáveis. Isso melhora a qualidade da especificação, evita repetição e facilita a manutenção, com arquivos menores e mais organizados.

Assim como no código-fonte, devemos:

- Desenvolver alterações em uma **feature branch**
- Utilizar ferramentas como **Redoc CLI** para validar o schema OpenAPI
- Executar **lint rules** para garantir qualidade

Se você estiver usando GitHub, utilize **GitHub Actions** para validar automaticamente a especificação OpenAPI em pull requests. Isso pode ser integrado ao processo de integração contínua.

O Redoc é uma ferramenta open source baseada em React que gera documentação de API a partir de especificações OpenAPI. É amplamente utilizado e praticamente se tornou um padrão na indústria.

O **Redoc CLI** é uma ferramenta complementar para gerenciamento dessas especificações. Ele permite:

- Quebrar uma especificação em múltiplos arquivos
- Reagrupar em um único arquivo
- Aplicar lint rules
- Visualizar documentação em tempo real durante o desenvolvimento

Existe também uma extensão OpenAPI para Visual Studio muito boa. Entre as funcionalidades:

- Autocomplete
- Syntax highlighting
- Preview de documentação em tempo real
- Destaque de erros de lint

Nesta aula, veremos:

- Um exemplo de documentação de API
- Como usar o OpenAPI starter
- Visualização no Visual Studio Code
- Uso do Redoc CLI

### API Docs como Código

- Seguir desenvolvimento **Spec First**
    - Especificações geradas automaticamente carecem de riqueza e podem gerar breaking changes
- Tratar documentação de API como código
- Dividir a especificação OpenAPI em componentes reutilizáveis
    - Pode crescer além de 15.000 linhas
    - Isso não é sustentável
- Como código-fonte:
    - Usar feature branch
    - Validar com Redoc CLI
    - Aplicar lint rules
    - Usar GitHub Actions para validação

### Redoc

- Redoc é uma aplicação open source em React que gera documentação a partir de OpenAPI
    - Amplamente utilizada e altamente configurável
- Redoc CLI:
    - Divide especificações em múltiplos arquivos
    - Aplica lint rules
    - Executa preview com live reload
- Extensão Redocly OpenAPI para Visual Studio:
    - Melhor editor OpenAPI
    - Suporte a file references
    - Autocomplete
    - Syntax highlight
    - Preview em tempo real
    - Destaque de erros de lint

### Próximos Passos

- Exemplo de API Docs com Redocly
- Criar repositório com OpenAPI Starter
- Revisar no Visual Studio
- Explorar Redocly CLI

### Links

- [Jember AI OpenAPI Specification (0.0.1)](https://apidocs.jember.ai/)
- https://github.com/Redocly/openapi-starter

### Passo a passo

1. Criar um repositório a partir do template
2. Fazer clone do repositório
3. Abrir na IDE Visual Studio Code
4. Executar no terminal:
    - `npm install`
5. Abrir `openapi.yaml`
6. Executar:
    - `npm run test`
7. Executar:
    - `npm run start`
8. Acessar:
    - [http://127.0.0.1:8080/](http://127.0.0.1:8080/)