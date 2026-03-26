Nesta aula, iniciamos a criação do arquivo `compose.yaml`.

### Conceitos principais

* O Docker Compose procura automaticamente por:

  * `compose.yaml`
  * `compose.yml`

* Estrutura básica:

```yaml
services:
  mysql:
    image: mysql:8
```

### Explicação didática

Aqui estamos convertendo um comando `docker run` para a sintaxe YAML.

Diferença importante:

| CLI Docker | Docker Compose |
| ---------- | -------------- |
| `=`        | `:`            |
| Flags      | Estrutura YAML |

### Comandos utilizados

* Subir containers:

```bash
docker compose up
```

* Modo detached:

```bash
docker compose up -d
```

* Parar containers:

```bash
docker compose stop
```

* Remover containers:

```bash
docker compose down
```

### Diferença entre `stop` e `down`

| Comando               | Comportamento                       |
| --------------------- | ----------------------------------- |
| `docker compose stop` | Apenas para os containers           |
| `docker compose down` | Remove containers, redes e recursos |