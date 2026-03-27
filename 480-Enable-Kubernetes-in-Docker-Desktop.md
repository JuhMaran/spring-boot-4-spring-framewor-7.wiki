O Kubernetes já vem instalado no Docker Desktop, porém desabilitado.

### Passos

1. Acessar **Settings**
2. Habilitar **Enable Kubernetes**
3. Aplicar e reiniciar

### O que acontece internamente

- Geração de certificados (comunicação criptografada)
- Criação do cluster
- Download de componentes
- Inicialização de controllers e networking

Observação:

- Containers do Kubernetes não aparecem no `docker ps` (ficam ocultos)
- Usuários Linux podem precisar instalar `kubectl`