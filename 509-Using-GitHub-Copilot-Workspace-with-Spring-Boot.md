_Utilizando GitHub Copilot Workspace com Spring Boot_

Neste vídeo, é demonstrado o uso do GitHub Copilot Workspace para geração de código com IA.

### Fluxo

- Criar prompt descrevendo:
    - API RESTful CRUD
    - Entidade JPA
    - DTO
    - MapStruct mapper
    - Repository
    - Service (interface + implementação)
    - Controller
    - Testes com MockMvc e Mockito
- Etapas:
    - **Brainstorming** → análise do repositório e proposta
    - **Generate Plan** → geração do plano
    - **Implement** → geração do código

### Observações

- Uso de `Jakarta` (substituindo `javax`)
- Lombok aplicado com `@Builder` e validações
- MapStruct para conversões
- Testes com suporte a Spring Security

### Benefícios

- Redução significativa de tempo de desenvolvimento
- Geração automática de código padrão
- Integração direta com GitHub e Pull Requests

### Copilot Workspace

- Task → Write

> Sua tarefa é criar uma API RESTful estilo CRUD para a tabela `document_categories` definida no arquivo `crew-schema.sql` e adicionar um script de migração Flyway para essa tabela. Criar uma nova entidade JPA `DocumentCategory` no pacote `dataintake.domain`. Criar um DTO correspondente no pacote `model`. Utilizar anotações do Project Lombok, incluindo `@Builder`. Os objetos devem conter validações conforme o banco de dados. Utilizar anotações do pacote Jakarta. Adicionar um mapper MapStruct para conversão entre DTO e entidade. Criar um repositório Spring Data. Criar interface e implementação de serviço para operações CRUD. Criar um controller Spring MVC para suportar CRUD. Adicionar testes unitários com Spring MVC Mock e Mockito. O controller é protegido com Spring Security, portanto incluir lógica de autenticação nos testes. Adicionar testes para validações.
> 
- Click → Brainstorming
- Click → Generate Plan

### Estrutura gerada

- `src/main/java/org/jemberai/dataintake/`
- `crew-schema.sql`
    - Script Flyway para `document_categories`
- `/domain/DocumentCategory`
    - Entidade JPA com Lombok e validações
- `/model/DocumentCategoryDTO`
    - DTO com Lombok e validações
- `/mappers/DocumentCategoryMapper`
    - Mapper MapStruct
- `/repositories/DocumentCategoryRepository`
    - Repositório Spring Data
- `/services/DocumentCategoryService`
    - Interface de serviço
- `/services/DocumentCategoryServiceImpl`
    - Implementação do serviço
- `/controllers/DocumentCategoryController`
    - Controller Spring MVC
- `/controllers/DocumentCategoryControllerTest`
    - Testes com MockMvc e Mockito
- `/resources/db/migration/V2__create_document_category.sql`
    - Script de migração Flyway
- Click → Implement Selected Files