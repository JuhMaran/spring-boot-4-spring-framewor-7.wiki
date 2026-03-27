# Assignment 53: Add Gateway Service

*Add the Gateway Service to Kuberentes*

### Assignment instructions

- Add Deployment for Gateway
    - Add necessary Env Variables
- Create Service for Gateway

```powershell
docker run --name gateway -d -p 8080:8080 -e SPRING_PROFILES_ACTIVE=docker --link auth-server:auth-server --link rest-mvc:rest-mvc --link reactive:reactive --link reactive-mongo:reactive-mongo spring-7-gateway:0.0.1-SNAPSHOT
```

### **Questions for this assignment**

**Can we connect to the Gateway in Kubernetes as it is deployed right now?**

- **Answer:** No. Although the Gateway is running inside the cluster, it is not exposed externally, so it cannot be accessed from outside Kubernetes.
- **Instructor Example:** No. The Gateway is deployed and has a service, but it is not accessible from outside the cluster. (Access to the Gateway is shown in the next lesson!)

[🇧🇷 Versão em Português]

### Instruções da atividade

- Adicionar um **Deployment** para o Gateway
    - Adicionar as variáveis de ambiente necessárias
- Criar um **Service** para o Gateway

### Perguntas desta atividade

**Podemos nos conectar ao Gateway no Kubernetes da forma como ele está implantado atualmente?**

- **Resposta:** Não. Embora o Gateway esteja em execução dentro do cluster, ele não está exposto externamente, portanto não pode ser acessado fora do Kubernetes.
- **Instrutor:** Não. O Gateway está implantado e possui um service, mas não está acessível fora do cluster. (O acesso ao Gateway é demonstrado na próxima aula!)

### Resolução da Atividade

```powershell
kubectl create deployment gateway --image=spring-7-gateway:0.0.1-SNAPSHOT --dry-run=client -o yaml > gateway-deployment.yaml
kubectl create service clusterip gateway --tcp=8080:8080 --dry-run=client -o yaml > gateway-service.yaml
vi gateway-deployment.yaml
kubectl apply -f gateway-deployment.yaml
kubectl apply -f gateway-service.yaml
kubectl get all
```