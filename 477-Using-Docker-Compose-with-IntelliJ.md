O IntelliJ oferece integração nativa com Docker Compose.

### Funcionalidades

* Iniciar/parar serviços via interface
* Visualizar logs
* Executar serviços individualmente
* Reiniciar containers

### Explicação didática

Essa integração facilita muito o desenvolvimento em projetos com múltiplos serviços.

Equivalente CLI:

```bash
docker compose up -d <service-name>
```

[Arquivo final: `compose.yaml`](https://github.com/JuhMaran/spring-boot-4-spring-framewor-7/blob/main/spring-7-docker-k8s/docker-compose/compose.yaml)