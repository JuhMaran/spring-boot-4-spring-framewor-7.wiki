# Assignment 52: Add Reactive Mongo

*Add Reactive Mongo*

### Assignment instructions

- Add Deployment for Reactive Mongo
    - Add necessary Env Variables
- Create Service for Reactive Mongo

```powershell
docker run --name reactive-mongo -d -e SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI=http://auth-server:9000 -e SFG_MONGOHOST=mongo -e SERVER_PORT=8080 --link auth-server:auth-server --link mongo:mongo spring-7-reactive-mongo:0.0.1-SNAPSHOT
```

### **Questions for this assignment**

**What is the environment variable `SFG_MONGOHOST` for?**

- **Answer:** The `SFG_MONGOHOST` environment variable is used to define the hostname of the Mongo database server, allowing the application to establish a connection with the Mongo instance.
- **Instructor Example:** `SFG_MONGOHOST` sets the hostname of the Mongo database server.

[🇧🇷 Versão em Português]

### Instruções da atividade

- Adicionar um **Deployment** para o Reactive Mongo
    - Adicionar as variáveis de ambiente necessárias
- Criar um **Service** para o Reactive Mongo

### Perguntas desta atividade

**Para que serve a variável de ambiente `SFG_MONGOHOST`?**

- **Resposta:**
    - A variável de ambiente `SFG_MONGOHOST` é utilizada para definir o hostname do servidor do banco de dados Mongo.
    - A variável de ambiente `SFG_MONGOHOST` é utilizada para definir o hostname do servidor do banco de dados Mongo, permitindo que a aplicação estabeleça conexão com a instância do Mongo.
- **Instrutor:** `SFG_MONGOHOST` define o hostname do servidor do banco de dados Mongo.

### Resolução da Atividade

```powershell
kubectl create deployment reactive-mongo --image=spring-7-reactive-mongo:0.0.1-SNAPSHOT --dry-run=client -o yaml > reactive-mongo-deployment.yaml
kubectl create service clusterip reactive-mongo --tcp=8080:8080 --dry-run=client -o yaml > reactive-mongo-service.yaml

kubectl apply -f reactive-mongo-deployment.yaml
kubectl apply -f reactive-mongo-service.yaml

kubectl get all
kubectl logs -f reactive-mongo-58c5b4c546-jdfc4

vi mongo-service.yaml # abre arquivo yaml para alteração

kubectl delete service mongo # exclui service
kubectl apply -f mongo-service.yaml # cria service
```