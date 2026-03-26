[🇺🇸 English Version]

### **Assignment instructions**

**Add Mongo Service**

- Add MongoDB to Docker Compose File
- Use docker run command as reference
- Recreate in Docker Compose using same parameters
- Test starting and stopping with Docker Compose

### **Questions for this assignment**

**Are we using Docker Compose V1 or V2?**

**Answer:** We are using Docker Compose V2. It has been the default version included with Docker Desktop for several years.

**Instructor:** V2. V2 has been the default version delivered with Docker Desktop for several years.

---

[🇧🇷 Versão em Português]

### Instruções da Atividade

**Adicionar Serviço Mongo**

- Adicione o MongoDB ao arquivo Docker Compose
- Utilize o comando `docker run` como referência
- Recrie no Docker Compose utilizando os mesmos parâmetros
- Teste a inicialização e parada com Docker Compose

**Estamos utilizando o Docker Compose V1 ou V2?**

- **Resposta:** Estamos utilizando o Docker Compose V2. Ele tem sido a versão padrão incluída no Docker Desktop há vários anos.
- **Instrutor:** V2. A versão V2 tem sido a versão padrão distribuída com o Docker Desktop há vários anos.

---

```yaml
services:
  mongo:
    container_name: mongo
    image: mongo
    platform: linux/amd64
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: root
    expose:
      - "27017"
```

* `docker compose up -d`