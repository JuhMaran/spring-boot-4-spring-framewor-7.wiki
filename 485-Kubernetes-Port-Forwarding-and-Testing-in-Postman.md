### Exposição local

```bash
kubectl port-forward service/gateway 8080:8080
```

### Fluxo

```mermaid
flowchart LR
    A[Postman] --> B[localhost:8080]
    B --> C[Gateway Service]
    C --> D[Auth Service]
    C --> E[Rest MVC]
    C --> F[Reactive]
```

### Problema com JWT

- `issuer` configurado como `localhost`
- Kubernetes usa hostname interno (`auth-server`)

### Correção

Configurar explicitamente:

```java
issuer = "http://auth-server:9000"
```

### Passos após alteração de código

1. Gerar nova imagem Docker
2. Publicar imagem
3. Remover deployment antigo:
    
    ```bash
    kubectl delete deployment auth-server
    kubectl delete service auth-server
    ```
    
4. Recriar com nova imagem

### Resultado Final

- Todos os serviços funcionando:
    - Auth Server
    - Gateway
    - MySQL
    - Mongo
    - Rest MVC
    - Reactive
    - Reactive Mongo
- Comunicação interna via DNS do Kubernetes
- Acesso externo via port-forward