Execução do MySQL:

```bash
docker run --name mysql -d \
-e MYSQL_USER=restadmin \
-e MYSQL_PASSWORD=password \
-e MYSQL_DATABASE=restdb \
-e MYSQL_ROOT_PASSWORD=password \
mysql:8
```

### Observações

* Porta **3306** usada internamente
* Não é necessário expor porta para host
* Comunicação ocorre via rede Docker