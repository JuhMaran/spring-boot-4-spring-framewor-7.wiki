Agora começamos a subir múltiplos serviços no Docker.

### Execução do Auth Server

```bash
docker run --name auth-server -h auth-server -d -p 9000:9000 spring-7-auth-server:0.0.1-SNAPSHOT
```

### Execução do Gateway

```bash
docker run --name gateway -d -p 8080:8080 --link auth-server:auth-server spring-7-gateway:0.0.1-SNAPSHOT
```

### Conceitos importantes

* `--link` → conecta containers (rede Docker)
* `-h` → define hostname do container

### Validação

* Requisição via Postman
* Obtenção de token JWT válida