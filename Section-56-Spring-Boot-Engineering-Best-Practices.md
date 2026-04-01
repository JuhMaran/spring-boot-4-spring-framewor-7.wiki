_Seção 56: Boas Práticas de Engenharia com Spring Boot_

505. [API Documentation as Code](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/505-API-Documentation-as-Code)
506. [CI/CD Using GitHub Actions for Your API Docs](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/506-CICD-Using-GitHub-Actions-for-Your-API-Docs)
507. [Best Practices with Project Lombok and Spring Boot](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/507-Best-Practices-with-Project-Lombok-and-Spring-Boot)
508. [Using GitHub Actions to Build and Test Spring Boot Maven Projects](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/508-Using-GitHub-Actions-to-Build-and-Test-Spring-Boot-Maven-Projects)
509. [Using GitHub Copilot Workspace with Spring Boot](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/509-Using-GitHub-Copilot-Workspace-with-Spring-Boot)
510. [Using Junie to Create Mermaid Diagrams From Your Project](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/510-Using-Junie-to-Create-Mermaid-Diagrams-From-Your-Project)
511. [Using Junie Followup Prompts](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/wiki/511-Using-Junie-Followup-Prompts)

## COMO POSSO CRIAR `ACTIONS_DEPLOY_KEY`?

### Passo a passo

1. **Gerar chave SSH**
    
    ```bash
    ssh-keygen -t ed25519 -C "github-actions-deploy-key"
    ```
    
    - Pressione Enter para aceitar o caminho padrão
    - Opcional: defina uma senha
2. **Localizar arquivos gerados**
    - Chave privada: `~/.ssh/id_ed25519`
    - Chave pública: `~/.ssh/id_ed25519.pub`
3. **Adicionar chave pública no repositório**
    - Acesse o repositório no GitHub
    - Vá em: **Settings → Deploy keys**
    - Clique em **Add deploy key**
    - Cole o conteúdo de `id_ed25519.pub`
    - Marque **Allow write access** (se necessário)
4. **Adicionar chave privada como secret**
    - Vá em: **Settings → Secrets and variables → Actions**
    - Clique em **New repository secret**
    - Nome: `ACTIONS_DEPLOY_KEY`
    - Valor: conteúdo de `id_ed25519`
5. **Utilizar no workflow**
    
    Exemplo:
    
    ```yaml
    - name: Setup SSH
      run: |
        mkdir -p ~/.ssh
        echo "${{ secrets.ACTIONS_DEPLOY_KEY }}" > ~/.ssh/id_ed25519
        chmod 600 ~/.ssh/id_ed25519
        ssh-keyscan github.com >> ~/.ssh/known_hosts
    ```