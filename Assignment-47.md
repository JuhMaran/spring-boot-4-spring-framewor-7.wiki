[**🇺🇸 English Version]**

*Add Reactive and Reactive Mongo to Compose File*

### Assignment instructions

**Add Reactive and Mongo Services**

- Add Reactive service to docker compose file
    - Uses H2 database, no need for Mongo
- Add Reactive Mongo Service
    - Add depends on Mongo

### Questions for this assignment

**What is the difference between the commands "docker compose stop" and "docker compose down”**

- **Answer:** The command `docker compose stop` only stops the running containers without removing them. The command `docker compose down` stops the containers, removes them, and also removes any networks created by the compose file.
    - `docker compose stop`: stops the running containers
    - `docker compose down`: stops and removes the containers, and also removes the networks created by the `compose.yaml` file
- **Instructor:** The command "docker compose stop", just stops the containers. The command "docker compose down" will stop the containers, remove the containers and any networks created.

---

[🇧🇷 Versão em Português]

_Adicionar Reactive e Reactive Mongo ao Compose File_

### Instruções da Atividade

**Adicionar Serviços Reactive e Mongo**

- Adicione o serviço Reactive ao arquivo docker compose
    - Utiliza banco de dados H2, não há necessidade de Mongo
- Adicione o serviço Reactive Mongo
    - Adicione `depends_on` para o Mongo

**Qual é a diferença entre os comandos "docker compose stop" e "docker compose down"?**

- **Resposta:** O comando `docker compose stop` apenas interrompe os containers em execução, sem removê-los. Já o comando `docker compose down` interrompe os containers, remove os containers e também remove quaisquer redes criadas pelo arquivo de compose.
    - `docker compose stop`: para os containers em execução
    - `docker compose down`: para e remove os containers, também remove as redes criadas pelo arquivo `compose.yaml`
- **Instrutor:** O comando "docker compose stop" apenas interrompe os containers. O comando "docker compose down" irá interromper os containers, remover os containers e quaisquer redes criadas.

### Resultado da Atividade

```
CONTAINER ID   IMAGE                                    COMMAND                  CREATED         STATUS         PORTS                 NAMES
d40c8bc4ef13   spring-7-rest-mvc:0.0.1-SNAPSHOT         "/cnb/process/web"       7 seconds ago   Up 5 seconds   8080/tcp              rest-mvc
57fe095f6e9a   spring-7-reactive-mongo:0.0.1-SNAPSHOT   "/cnb/process/web"       7 seconds ago   Up 5 seconds   8080/tcp              reactive-mongo
556ddf9fc27b   mongo                                    "docker-entrypoint.s…"   7 seconds ago   Up 6 seconds   27017/tcp             mongo
7714eff80058   mysql:latest                             "docker-entrypoint.s…"   7 seconds ago   Up 6 seconds   3306/tcp, 33060/tcp   mysql
1de05485e6b8   spring-7-reactive:0.0.1-SNAPSHOT         "/cnb/process/web"       7 seconds ago   Up 6 seconds   8080/tcp              reactive
0a65cc5d390a   spring-7-auth-server:0.0.1-SNAPSHOT      "/cnb/process/web"       7 seconds ago   Up 6 seconds   9000/tcp              auth-server
```