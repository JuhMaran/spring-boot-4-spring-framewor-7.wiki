# Assignment 50: Add RestMVC

[**🇺🇸 Versão em Inglês**]

*Add RestMVC service to cluster*

### Assignment instructions

- Add Deployment for Rest MVC
    - Add necessary Env Variables
- Create Service for Rest MVC

```powershell
docker run --name rest-mvc -d -p 8081:8080 -e SPRING_PROFILES_ACTIVE=localmysql -e SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI=http://auth-server:9000 -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/restdb -e SERVER_PORT=8080 --link auth-server:auth-server --link mysql:mysql spring-6-rest-mvc:0.0.1-SNAPSHOT
```

### **Questions for this assignment**

**If we are running the service on port 8080, why isn't there a port conflict?**

- **Answer:** Because each service runs in an isolated environment within the cluster, allowing the same port to be reused without conflicts.
- **Instructor Example:** The service is assigned its own IP address in the cluster, thus no port conflict.

[🇧🇷 Versão em Português]

### Instruções da atividade

- Adicionar um **Deployment** para o Rest MVC
    - Adicionar as variáveis de ambiente necessárias
- Criar um **Service** para o Rest MVC

```powershell
docker run --name rest-mvc -d -p 8081:8080 -e SPRING_PROFILES_ACTIVE=localmysql -e SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI=http://auth-server:9000 -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/restdb -e SERVER_PORT=8080 --link auth-server:auth-server --link mysql:mysql spring-6-rest-mvc:0.0.1-SNAPSHOT
```

### Perguntas desta atividade

**Se estamos executando o serviço na porta 8080, por que não há conflito de portas?**

- **Resposta:** Porque cada serviço é executado em um ambiente isolado dentro do cluster, permitindo que a mesma porta seja reutilizada sem conflitos.
- **Instrutor:** O serviço recebe seu próprio endereço IP dentro do cluster, portanto não há conflito de portas.

### Resolução da Atividade

```powershell
kubectl create deployment rest-mvc --image=spring-7-rest-mvc:0.0.1-SNAPSHOT --dry-run=client -o yaml > rest-mvc-deployment.yaml
kubectl create service clusterip rest-mvc --tcp=8080:8080 --dry-run=client -o yaml > rest-mvc-service.yaml

# Após criar o arquivo e altera-lo deve executar o comando apply
kubectl apply -f rest-mvc-deployment.yaml
kubectl apply -f rest-mvc-service.yaml
```