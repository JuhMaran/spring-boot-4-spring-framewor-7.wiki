[**🇺🇸 Versão em Inglês**]

*Add MySQL*

### Assignment instructions

- Add Deployment for MySQL
    - Add necessary Env Variables
- Create Service for MySQL
- `docker run --name mysql -d -e MYSQL_USER=restadmin -e MYSQL_PASSWORD=password -e MYSQL_DATABASE=restdb -e MYSQL_ROOT_PASSWORD=password mysql:8`

### **Questions for this assignment**

**What does K8s mean?**

**Instructor Example:** K8s is a common abbreviation for Kubernetes. K<eight letters>s.

- **Answer:** K8s is the abbreviation for Kubernetes. K<eight letters>s.
- **Instructor:** K8s is a common abbreviation for Kubernetes. K<eight letters>s.

[🇧🇷 Versão em Português]

### Instruções da atividade

- Adicionar um **Deployment** para o MySQL
    - Adicionar as variáveis de ambiente necessárias
- Criar um **Service** para o MySQL
- `docker run --name mysql -d -e MYSQL_USER=restadmin -e MYSQL_PASSWORD=password -e MYSQL_DATABASE=restdb -e MYSQL_ROOT_PASSWORD=password mysql:8`

### Perguntas desta atividade

**O que significa K8s?**

- Resposta: K8s é a abreviação para Kubernetes. K<oito letras>s.
- Instrutor: K8s é uma abreviação comum para Kubernetes. K<oito letras>s.

### Resolução da Atividade

```powershell
kubectl create deployment mysql --image=mysql:latest --dry-run=client -o yaml > mysql-deployment.yaml
kubectl create service clusterip mysql --tcp=3606:3606 --dry-run=client -o yaml > mysql-service.yaml

kubectl apply -f mysql-deployment.yaml
kubectl apply -f mysql-service.yaml

kubectl get all
```