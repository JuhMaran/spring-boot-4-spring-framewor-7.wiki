# Assignment 51: Add Reactive Service

*Add Deployment and Service for Reactive Service*

### Assignment instructions

- Add Deployment for Reactive
    - Add necessary Env Variables
- Create Service for Reactive

```powershell
docker run --name reactive -d -p 8082:8082 -e SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI=http://auth-server:9000 --link auth-server:auth-server spring-7-reactive:0.0.1-SNAPSHOT
```

### **Questions for this assignment**

**What is the command to list all running components in Kubernetes?**

- **Answer:** The command to list all running components in K8s is `kubectl get all`.
- **Instructor Example:** `kubectl get all`

[🇧🇷 Versão em Português]

### Instruções da atividade

- Adicionar um **Deployment** para o Reactive
    - Adicionar as variáveis de ambiente necessárias
- Criar um **Service** para o Reactive

```powershell
docker run --name reactive -d -p 8082:8082 -e SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI=http://auth-server:9000 --link auth-server:auth-server spring-7-reactive:0.0.1-SNAPSHOT
```

### Perguntas desta atividade

**Qual é o comando para listar todos os componentes em execução no Kubernetes?**

- **Resposta:** O comando para listar todos os componentes em execução no K8s é `kubectl get all`
- **Instrutor:** `kubectl get all`

### Resolução da Atividade

```powershell
kubectl create deployment reactive --image=spring-7-reactive:0.0.1-SNAPSHOT --dry-run=client -o yaml > reactive-deployment.yaml
kubectl create service clusterip reactive --tcp=8080 --dry-run=client -o yaml > reactive-service.yaml

kubectl apply -f reactive-deployment.yaml
kubectl apply -f reactive-service.yaml

kubectl get all
```