_Executando Imagens com Docker_

Nesta aula, trabalhamos com a imagem criada anteriormente (gateway).

### Inspecionando a imagem

```bash
docker image inspect spring-7-gateway:0.0.1-SNAPSHOT
```

Esse comando fornece:

* ID da imagem
* Tags
* Metadados
* Arquitetura
* Camadas (layers)
* Buildpacks utilizados

É útil para entender como a imagem foi construída.

### Executando a imagem

Execução simples:

```bash
docker run spring-7-gateway:0.0.1-SNAPSHOT
```

Execução com mapeamento de porta:

```bash
docker run -p 8080:8080 spring-7-gateway:0.0.1-SNAPSHOT
```

Execução em background:

```bash
docker run -d -p 8080:8080 spring-7-gateway:0.0.1-SNAPSHOT
```

### Conceitos importantes

* `-p` → mapeamento de portas (host:container)
* `-d` → execução em segundo plano
* `docker ps` → lista containers em execução
* `docker stop <id>` → para container
* `docker start <id>` → reinicia container
* `docker logs -f <container>` → acompanha logs

Também é possível nomear containers:

```bash
docker run --name gateway -d -p 8080:8080 spring-7-gateway:0.0.1-SNAPSHOT
```