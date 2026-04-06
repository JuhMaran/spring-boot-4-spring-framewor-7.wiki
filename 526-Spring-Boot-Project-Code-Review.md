_KBE - Revisão de Código do Projeto Spring Boot_

[[SFG Brewery API (1.1)](https://sfg-beer-works.github.io/brewery-api/)](https://sfg-beer-works.github.io/brewery-api/)

Neste vídeo, será realizada uma revisão de código da aplicação Spring Boot que será utilizada no curso.

Na tela, é possível visualizar a definição da API. A aplicação Spring Boot utilizada neste curso é uma aplicação simples baseada em Spring MVC REST.

Existe um serviço de cervejas (*beer service*) com os seguintes endpoints implementados:

- Listar cervejas
- Criar cerveja
- Buscar cerveja por ID
- Atualizar cerveja por ID
- Remover cerveja por ID
- Buscar cerveja por UPC

Trata-se de um conjunto de operações RESTful que podem ser exploradas por meio dessa API.

O link da documentação será disponibilizado nos recursos do curso, assim como o projeto utilizado, denominado **KB Brewery**, que implementa essa API REST.

Este curso assume que o aluno já possui conhecimento prévio em desenvolvimento com Spring. Portanto, não será abordado como construir uma API REST com Spring, pois esse conteúdo já é amplamente coberto em outros materiais.

Para acompanhar o curso, é necessário compreender os fundamentos de Spring MVC e a criação de APIs REST.

### Revisão do Projeto

O projeto está aberto no IntelliJ, importado a partir do GitHub.

### Dependências (Maven)

- Spring Boot versão **2.4.5** (versão mais recente no momento da gravação)
- Java 11 definido nas propriedades
- Uso de:
    - MapStruct
    - Project Lombok

Dependências Spring:

- `spring-boot-starter-web` (Spring MVC, não WebFlux)
- `spring-boot-starter-data-jpa` (JPA + Hibernate)
- Dependência de validação (necessária explicitamente em versões mais recentes do Spring Boot)

Outras dependências:

- H2 Database (em memória)
- Lombok
- MapStruct

### Plugins de Build

- `spring-boot-maven-plugin`
- Exclusão de versão de Lombok
- Configuração de *annotation processors* para MapStruct e Lombok

Configuração importante:

- Argumento de compilação para que o MapStruct gere mappers como componentes Spring (permitindo *dependency injection*)

### Inicialização de Dados

- Classe `BeerLoader` implementa `CommandLineRunner`
- Inicializa o banco H2 com 30 registros de cervejas

### Persistência

- Uso de JPA tradicional
- Entidades anotadas com JPA e Lombok
- Uso do padrão *builder*

### Camada de Transferência

- Uso de DTOs
- Conversão entre entidade e DTO via MapStruct

### Camada de Repositório

- Uso de Spring Data JPA
- Implementação do padrão *Repository*

### Camada de Serviço

- Interface + implementação
- Responsável por regras de negócio e acesso ao repositório

### Camada Web (Controller)

- Controller Spring MVC
- Mapeamento de endpoints REST
- Uso do serviço para operações CRUD

### Execução da Aplicação

- Aplicação executa na porta **8080**
- Banco H2 é inicializado automaticamente
- API disponível para testes via Postman ou curl