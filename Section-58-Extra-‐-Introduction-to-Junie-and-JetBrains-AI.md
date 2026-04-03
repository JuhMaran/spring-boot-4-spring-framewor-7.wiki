_Seção 58: Extra - Introdução ao Junie e JetBrains AI_

## 513. Installing JetBrains AI and Junie

_Instalando JetBrains AI e Junie_

Tudo bem utilizar JetBrains, Junie e suas ferramentas AI Pro. É necessário possuir uma assinatura. A JetBrains oferece um plano gratuito. Você pode ver aqui que recebe uma pequena alocação de créditos para testar a ferramenta.

Não sei se isso será suficiente para completar todo o curso, mas deve permitir um bom avanço se você for iniciante no ecossistema JetBrains.

Eu tenho um teste de 120 dias. Veja a primeira seção do curso para mais detalhes. A JetBrains comentou sobre expandir os créditos de AI para esse programa. Não tenho detalhes no momento, mas atualizarei essa seção quando houver informações.

Você pode ver que existem três níveis:

- Free: quantidade muito pequena de tokens
- AI Pro: mais tokens
- AI Ultimate: maior quantidade de tokens

Os valores são aproximadamente 10 e 20 dólares por mês, respectivamente. Isso é justificável, pois utilizam modelos hospedados por OpenAI, Anthropic e Google, o que gera custos. Quanto mais você utiliza, mais a JetBrains paga pelo uso desses modelos.

Considerando o ganho de produtividade, o custo é razoável.

### Recursos dos planos

Todos os planos incluem:

- Code completion
- Chat AI no editor
- Workflows
- Agente de código Junie

A versão enterprise do Junie ainda está em desenvolvimento.

### Modelos e créditos

- Suporte a modelos locais
- Modelos em nuvem de terceiros (OpenAI, Gemini e Claude)
- Créditos classificados como pequeno, médio ou grande (sem números exatos divulgados)

O plano AI Pro fornece créditos médios, enquanto o AI Ultimate fornece créditos altos.

O instrutor utiliza o plano AI Ultimate devido ao uso frequente do Junie no dia a dia.

As ferramentas estão disponíveis em todas as IDEs da JetBrains, além de Resharper e Android Studio.

### Segurança e privacidade

- A JetBrains não utiliza seus dados para treinamento
- Não retém seus dados
- Possibilidade de configurar arquivo `.aiignore`
- Ativar/desativar AI por organização

### Recursos enterprise

- Gerenciamento avançado de usuários e grupos
- Autenticação SSL
- Controle de assinaturas e acessos

### Configuração no IntelliJ

Para utilizar os recursos, é necessário instalar dois plugins:

- JetBrains AI Assistant
- JetBrains Junie

Após adquirir a assinatura:

1. Fazer login na IDE com sua conta JetBrains
2. Instalar os plugins
3. Mantê-los atualizados

O Junie está em constante evolução, com atualizações frequentes.

Para prosseguir no curso:

- É necessário possuir uma assinatura AI (mesmo que gratuita)
- Instalar os dois plugins

## 514. Hello World with JetBrains AI

_Hello World com JetBrains AI_

Anteriormente não estava claro, mas existem dois produtos:

- Junie (agente de código)
- JetBrains AI (assistente AI)

O JetBrains AI oferece:

- Janela de chat
- Interação com arquivos do projeto
- Perguntas sobre código
- Uso de diferentes modelos

Apesar disso, a funcionalidade de perguntas gerais não é tão útil quanto outras.

### Geração de código com AI

Exemplo: criação de uma nova classe Java com prompt:

> add a new JUnit five test which outputs Hello World to the console
> 

Ao pressionar **Tab**, o AI gera o código.

### Características

- Atua principalmente na classe atual
- Útil para:
    - Pequenas modificações
    - Refatorações
    - Lembrar sintaxe

Basta descrever em inglês o que deseja fazer.

### Diferença entre ferramentas

- JetBrains AI: atua localmente na classe
- Junie:
    - Analisa o projeto inteiro
    - Cria arquivos
    - Edita código
    - Executa tarefas completas

Conclusão:

- Junie = agente de desenvolvimento
- JetBrains AI = assistente de código

## 515. Create a Spring Boot Project Using Inializer

_Criando um Projeto Spring Boot com Initializer_

Este projeto será versionado no GitHub.

### Configuração do projeto

- Project: Maven
- Language: Java
- Spring Boot 4
- Group: `guru.springframework`
- Artifact: `juniemvc`
- Package: `guru.springframework.juniemvc`
- Packaging: Jar
- Configuration: YAML
- Java: 25

### Dependências

- Spring Web
- Lombok
- Spring Data JPA
- H2 Database
- Flyway Migration
- Validation

### Estrutura gerada

- Classe principal (Spring Boot)
- Diretório `resources`
- `application.properties` básico
- Classe de teste padrão
- Arquivo HELP com guias e tutoriais

O projeto é uma base simples que será evoluída com Junie nos próximos passos.

## 516. Create a JPA Entity Junie

_Criando uma Entidade JPA com Junie_

O projeto foi adicionado ao GitHub (com README).

### Estratégia

- Criar uma branch: `create-jpa-entity`
- Sempre trabalhar em branches ao usar AI

### Prompt

Criar entidade JPA `Beer` com:

- Lombok: getters, setters, builder, construtores
- Campos:
    - Integer id
    - Integer version
    - String beerName
    - String beerStyle
    - String upc
    - Integer quantityOnHand
    - BigDecimal price
    - LocalDateTime createdDate
    - LocalDateTime updateDate

### Resultado

Junie:

- Criou pacote `entities`
- Criou classe `Beer`
- Usou `LocalDateTime`
- Aplicou anotações Hibernate (`@CreationTimestamp`, `@UpdateTimestamp`) após ajuste

### Observações

- Pode ser necessário refinar com prompts adicionais
- Trabalhar sempre em branch facilita correções

## 517. Create JPA Repository and Tests with Junie

_Criando Repository JPA e Testes com Junie_

### Branch

`create-jpa-repository-and-test`

### Prompt

- Criar repository Spring Data JPA
- Criar testes CRUD
- Validar execução

### Resultado

Junie:

- Criou interface `BeerRepository`
- Criou testes com `@DataJpaTest`
- Detectou erro (tabela inexistente)
- Ajustou `application.properties` com `ddl-auto=create-drop`

### Testes gerados

- save
- findById
- update
- delete
- list

### Observações

- Junie consegue corrigir falhas automaticamente
- Ainda é necessário revisar código gerado

## 518. Create Service Layer and Spring MVC Controller

_Criando Service Layer e Controller Spring MVC_

### Branch

`create-service-layer-and-controller`

### Prompt

- Criar controller
- Criar service interface + implementação
- Usar repository
- Criar testes MockMVC

### Resultado

Junie:

- Criou pacote `services`
- Criou interface e implementação
- Criou controller REST
- Criou testes com Mockito

### Destaques

- Endpoint gerado automaticamente: `/api/v1/beers`
- Uso de `MockMvc`
- Uso de `Mockito` sem instrução explícita

### Ajustes automáticos

- Corrigiu uso de `@MockBean` (deprecated)
- Ajustou testes até passarem

### Resultado final

- ~250 linhas de código geradas
- Testes passando

## 519. Create Additional Controller Endpoints

_Criando Endpoints Adicionais no Controller_

### Objetivo

Adicionar:

- Update
- Delete
- Testes adicionais
- Testes de service

### Prompt

- Inspecionar `BeerController`
- Adicionar endpoints
- Criar métodos no service
- Criar testes

### Resultado

Junie:

- Atualizou controller
- Criou métodos no service
- Criou testes adicionais
- Criou testes de service

### Funcionalidades adicionadas

- PUT (update)
- DELETE
- Testes de sucesso e erro (not found)

### Recursos úteis

- Visualização de diff
- Geração de Javadoc
- Refatoração automática

### Observações

- Código pode não ser perfeito, mas é funcional
- Junie é eficaz para evolução incremental do projeto