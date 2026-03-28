Nesta aula, é criado um projeto simples utilizando o Spring Initializr, com ajustes no `pom.xml`.

### Principais Ajustes

- Remoção de dependências desnecessárias do Spring Boot
- Projeto não utilizará `spring-boot-starter`
- Não haverá testes
- Remoção do plugin de geração de *fat jar*
- Uso apenas de um **jar simples**

### Dependências Mantidas

- `spring-boot-starter-parent` (gerenciamento de dependências)
- `lombok`
- `spring-boot-starter-validation`

### Estrutura do Projeto

- Projeto conterá apenas POJOs (DTOs e mensagens)
- Classes copiadas do projeto original (exceto específicas como CSV)
- Uso de anotações de validação

### Instalação no Repositório Local

Executar:

```bash
mvn install
```

Isso instala o artefato no repositório local (`~/.m2`), permitindo reutilização em outros projetos.

### Problema com Jackson

Foi identificado problema de serialização/deserialização devido à ausência de construtores.

**Solução:**

Adicionar:

- `@AllArgsConstructor`
- `@NoArgsConstructor`