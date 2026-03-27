### Ajuste necessário

Adicionar variáveis no YAML:

```yaml
env:
  - name: MONGO_INITDB_ROOT_USERNAME
    value: root
  - name: MONGO_INITDB_ROOT_PASSWORD
    value: root
```

### Processo

1. Remover recursos:
    
    ```bash
    kubectl delete service mongo
    kubectl delete deployment mongo
    ```
    
2. Atualizar YAML
3. Reaplicar:
    
    ```bash
    kubectl apply -f mongo-deployment.yaml
    kubectl apply -f mongo-service.yaml
    ```