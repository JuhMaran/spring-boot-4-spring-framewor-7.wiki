## Etapas

### 1. Gerar deployment:

```bash
kubectl create deployment mongo --image=mongo --dry-run=client -o yaml > mongo-deployment.yaml
```

### 2. Aplicar:

```bash
kubectl apply -f mongo-deployment.yaml
```

### 3. Criar service:

```bash
kubectl create service clusterip mongo --tcp=27017:27017 --dry-run=client -o yaml > mongo-service.yaml
```

### 4. Aplicar:

```bash
kubectl apply -f mongo-service.yaml
```