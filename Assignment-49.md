# Assignment 49: Add AuthService

[**🇺🇸 Versão em Inglês**]

*Add Deployment for Auth Server*

### Assignment instructions

- Add Deployment for Auth Server
    - Add necessary Env Variables
- Create Service for Auth Server
- `docker run --name auth-server -h auth-server -d -p 9000:9000 spring-7-auth-server:0.0.1-SNAPSHOT`

### **Questions for this assignment**

**What is the origin of the word Kubernetes?**

- **Answer:** The name Kubernetes originates from Greek, meaning helmsman or pilot.
- **Instructor Example:** The name Kubernetes originates from a Greek term meaning helmsman or pilot.

[🇧🇷 Versão em Português]

### Instruções da atividade

- Adicionar um **Deployment** para o Auth Server
    - Adicionar as variáveis de ambiente necessárias
- Criar um **Service** para o Auth Server
- `docker run --name auth-server -h auth-server -d -p 9000:9000 spring-7-auth-server:0.0.1-SNAPSHOT`

### Perguntas desta atividade

**Qual é a origem da palavra Kubernetes?**

- **Resposta:** O nome Kubernetes tem origem no Grego, significando timoneiro ou piloto.
- **Instrutor:** O nome Kubernetes tem origem em um termo grego que significa “timoneiro” ou “piloto”.

### Resolução da Atividade

```powershell
docker run --name auth-server -h auth-server -d -p 9000:9000 spring-7-auth-server:0.0.1-SNAPSHOT

kubectl create deployment auth-server --image=spring-7-auth-server:0.0.1-SNAPSHOT --dry-run=client -o yaml > auth-server-deployment.yaml
kubectl create service clusterip auth-server --tcp=9000:9000 --dry-run=client -o yaml > auth-server-service.yaml

kubectl apply -f auth-server-deployment.yaml
kubectl apply -f auth-server-service.yaml

kubectl get all
ls
```