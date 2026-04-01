_CI/CD usando GitHub Actions para sua documentação de API_

Neste vídeo, vamos falar sobre CI/CD para documentação de API.

**Continuous Integration (CI)** e **Continuous Deployment (CD)** são boas práticas na engenharia de software — e também podem ser aplicadas à documentação de APIs usando GitHub Actions.

### CI para documentação de API

Você pode configurar uma GitHub Action para executar lint (Redoc CLI) a cada pull request. Isso cria um **quality gate** para sua documentação, assim como testes automatizados fazem para código.

### CD para documentação de API

A documentação pode ser publicada automaticamente no **GitHub Pages** ao fazer commit na branch `main`.

### COMO CRIAR `ACTIONS_DEPLOY_KEY`

### Passo 1: Gerar chave SSH

```bash
ssh-keygen -t rsa -b 4096 -C "github-actions"
```

Isso irá gerar:

- Chave pública (`.pub`)
- Chave privada

### Passo 2: Adicionar como Deploy Key

1. Acesse o repositório no GitHub
2. Vá em:
**Settings → Deploy Keys**
3. Clique em **Add deploy key**
4. Cole a **chave pública**
5. Marque **Allow write access**

### Passo 3: Adicionar como Secret

1. Vá em:
**Settings → Secrets and Variables → Actions**
2. Clique em **New repository secret**
3. Nome:
    
    ```
    ACTIONS_DEPLOY_KEY
    ```
    
4. Valor:
    - Cole a **chave privada**

### Observação

- A chave pública vai em **Deploy Keys**
- A chave privada vai em **Secrets**
- Nunca exponha a chave privada

### CI/CD para documentação de API

- CI/CD é uma boa prática
- Pode ser aplicado à documentação
- CI:
    - Executar lint em PR
- CD:
    - Publicar automaticamente no GitHub Pages