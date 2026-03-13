# Documento Técnico

## Uso de Comandos MongoDB em Ambiente Docker

### 1. Introdução

Este documento descreve o funcionamento dos principais comandos utilizados para operar o **MongoDB executando dentro de um container Docker**. O objetivo é explicar como administrar o banco, visualizar logs, acessar o shell interativo e realizar operações de diagnóstico e manutenção utilizando o terminal.

O uso de **Docker** permite executar o MongoDB de forma isolada e portátil, facilitando a criação de ambientes de desenvolvimento e teste.

---

# 2. Arquitetura do Ambiente

A arquitetura básica utilizada neste cenário consiste em:

* **Docker Desktop**
* **Container MongoDB**
* **Cliente MongoDB (mongosh)**
* **Aplicação (ex: Spring Boot Reactive)**

Fluxo simplificado:

```
Aplicação Spring Boot
        │
        ▼
localhost:27017
        │
        ▼
Docker Container (MongoDB)
        │
        ▼
Database MongoDB
```

---

# 3. Comandos Docker para Administração do MongoDB

## 3.1 Listar Containers em Execução

Comando utilizado para verificar se o container MongoDB está ativo.

```bash
docker ps
```

Exemplo de saída:

```
CONTAINER ID   IMAGE   NAME
e82a3a12ab3f   mongo   mongodb
```

Informações exibidas:

| Campo        | Descrição                  |
| ------------ | -------------------------- |
| CONTAINER ID | Identificador do container |
| IMAGE        | Imagem utilizada           |
| NAME         | Nome do container          |

---

# 4. Visualização de Logs do MongoDB

Os logs do MongoDB são essenciais para diagnóstico de erros de autenticação, conexões e falhas do banco.

## 4.1 Visualizar logs completos

```bash
docker logs mongodb
```

Este comando exibe todo o histórico de logs desde a inicialização do container.

---

## 4.2 Visualizar logs em tempo real

```bash
docker logs -f mongodb
```

O parâmetro `-f` (**follow**) acompanha os logs continuamente, funcionando como um console ao vivo.

Exemplo de saída:

```
Waiting for connections on port 27017
Connection accepted from 127.0.0.1
Authentication succeeded
```

Para interromper a visualização:

```
CTRL + C
```

---

## 4.3 Exibir apenas as últimas linhas do log

```bash
docker logs --tail 50 mongodb
```

Mostra somente as **últimas 50 linhas**, útil quando o log é muito grande.

---

## 4.4 Exibir logs com timestamp

```bash
docker logs -t mongodb
```

Exemplo:

```
2026-03-12T23:54:46.501+00:00 Waiting for connections
```

Isso permite correlacionar eventos com logs da aplicação.

---

# 5. Acesso ao Container MongoDB

Para executar comandos diretamente dentro do container utiliza-se `docker exec`.

## 5.1 Abrir terminal no container

```bash
docker exec -it mongodb bash
```

Parâmetros:

| Parâmetro | Descrição                          |
| --------- | ---------------------------------- |
| `exec`    | executa comando em container ativo |
| `-it`     | modo interativo                    |
| `mongodb` | nome do container                  |
| `bash`    | shell executado                    |

---

# 6. Acesso ao Mongo Shell (mongosh)

O **mongosh** é o cliente oficial para interação com o MongoDB.

## 6.1 Acessar o shell MongoDB

```bash
docker exec -it mongodb mongosh
```

Este comando abre um terminal conectado ao banco.

Exemplo:

```
test>
```

---

## 6.2 Conectar com autenticação

```bash
docker exec -it mongodb mongosh -u root -p root --authenticationDatabase admin
```

Parâmetros:

| Parâmetro                  | Descrição                          |
| -------------------------- | ---------------------------------- |
| `-u`                       | usuário                            |
| `-p`                       | senha                              |
| `--authenticationDatabase` | database onde o usuário foi criado |

---

# 7. Comandos MongoDB no Shell

Após acessar o `mongosh`, diversos comandos administrativos podem ser utilizados.

---

## 7.1 Selecionar database

```javascript
use spring-reactive-mongo
```

Se não existir, será criada quando um documento for inserido.

---

## 7.2 Listar usuários

```javascript
show users
```

Exemplo:

```
{
 user: 'root',
 db: 'spring-reactive-mongo'
}
```

---

## 7.3 Criar usuário

```javascript
db.createUser({
  user: "root",
  pwd: "root",
  roles: [
    { role: "readWrite", db: "sfg" },
    { role: "dbAdmin", db: "sfg" }
  ]
})
```

---

## 7.4 Listar databases

```javascript
show dbs
```

---

## 7.5 Inserir documento

```javascript
db.beer.insertOne({
 name: "IPA",
 price: 10
})
```

---

## 7.6 Buscar documentos

```javascript
db.beer.find()
```

---

# 8. Monitoramento de Conexões

Quando uma aplicação (ex: Spring Boot) conecta ao MongoDB, os logs mostram eventos como:

```
Connection accepted from 127.0.0.1
Authentication succeeded
```

Erros de autenticação aparecem como:

```
Authentication failed
```

Essas mensagens podem ser verificadas com:

```bash
docker logs -f mongodb
```

---

# 9. Boas Práticas

1. Sempre utilizar autenticação em ambientes Docker.
2. Monitorar logs regularmente para identificar falhas.
3. Usar `docker logs --tail` para evitar leitura excessiva de logs.
4. Criar usuários específicos para aplicações.
5. Evitar usar o usuário `root` em aplicações produtivas.

---

# 10. Conclusão

O uso do MongoDB em conjunto com Docker oferece um ambiente altamente portátil e simples de gerenciar. Os comandos apresentados neste documento permitem administrar o container, acessar o banco, visualizar logs e diagnosticar problemas com eficiência.

A combinação de **Docker CLI**, **mongosh** e **logs do container** fornece ferramentas suficientes para operar e monitorar o MongoDB em ambientes de desenvolvimento e produção.
