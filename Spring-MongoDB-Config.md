# Configuração do Spring com MongoDB usando MongoDB Compass

## 1. Introdução

Este documento descreve o processo de configuração de uma aplicação **Spring Boot** utilizando **MongoDB** como banco de dados NoSQL, com gerenciamento e visualização através do **MongoDB Compass**.

A aplicação utiliza **Spring Data MongoDB Reactive**, permitindo operações assíncronas e não bloqueantes com o banco de dados.

---

# 2. Tecnologias Utilizadas

| Tecnologia          | Descrição                                         |
| ------------------- | ------------------------------------------------- |
| Spring Boot         | Framework para desenvolvimento de aplicações Java |
| Spring Data MongoDB | Integração do Spring com MongoDB                  |
| MongoDB             | Banco de dados NoSQL orientado a documentos       |
| MongoDB Compass     | Interface gráfica para administração do MongoDB   |

---

# 3. Estrutura de Autenticação do MongoDB

No MongoDB, usuários são associados a um **database de autenticação**.

No caso da configuração utilizada:

| Parâmetro                | Valor |
| ------------------------ | ----- |
| Usuário                  | root  |
| Senha                    | root  |
| Database de autenticação | admin |
| Database da aplicação    | sfg   |

---

# 4. Criação do Usuário no MongoDB

Para habilitar autenticação, é necessário criar um usuário administrativo.

### Passos

1. Abrir o MongoDB Compass
2. Conectar ao servidor MongoDB
3. Abrir o terminal integrado ou utilizar o shell

Executar o comando:

```javascript
use admin

db.createUser({
  user: "root",
  pwd: "root",
  roles: [
    { role: "root", db: "admin" }
  ]
})
```

### Verificação do Usuário

```javascript
db.getUsers()
```

Resultado esperado:

```json
{
  "user": "root",
  "db": "admin",
  "roles": [
    { "role": "root", "db": "admin" }
  ]
}
```

---

# 5. Configuração da Aplicação Spring

A conexão com o MongoDB é configurada através do arquivo:

```
application.yaml
```

### Configuração recomendada

```yaml
spring:
  data:
    mongodb:
      uri: mongodb://root:root@localhost:27017/sfg?authSource=admin
```

OU

```yaml
spring:
  mongodb:
    uri: mongodb://root:root@localhost:27017/sfg?authSource=admin
```


### Explicação da URI

| Elemento         | Descrição                          |
| ---------------- | ---------------------------------- |
| root             | usuário do MongoDB                 |
| root             | senha do usuário                   |
| localhost        | endereço do servidor               |
| 27017            | porta padrão do MongoDB            |
| sfg              | database utilizado pela aplicação  |
| authSource=admin | database onde o usuário foi criado |

---

# 6. Dependência do Projeto

Para utilizar MongoDB reativo no Spring, é necessário incluir a dependência:

### Maven

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-mongodb-reactive</artifactId>
</dependency>
```

---

# 7. Funcionamento da Integração

Ao iniciar a aplicação:

1. O Spring Boot cria automaticamente um **MongoClient**
2. A conexão é estabelecida com o MongoDB
3. O database **sfg** é utilizado pela aplicação
4. Collections são criadas automaticamente quando documentos são persistidos

A comunicação ocorre através do **driver reativo do MongoDB**, permitindo operações não bloqueantes.

---

# 8. Boas Práticas

Para ambientes de produção recomenda-se:

### 1. Não utilizar o usuário root

Criar um usuário específico para a aplicação:

```javascript
use sfg

db.createUser({
  user: "spring",
  pwd: "spring123",
  roles: [
    { role: "readWrite", db: "sfg" }
  ]
})
```

Configuração no Spring:

```yaml
spring:
  data:
    mongodb:
      uri: mongodb://spring:spring123@localhost:27017/sfg?authSource=sfg
```

OU

```yaml
spring:
  mongodb:
    uri: mongodb://spring:spring123@localhost:27017/sfg?authSource=sfg
```

---

### 2. Separação de responsabilidades

| Usuário | Função                 |
| ------- | ---------------------- |
| root    | administração do banco |
| spring  | acesso da aplicação    |

---

### 3. Segurança

Recomenda-se também:

* uso de **senhas fortes**
* restrição de acesso por rede
* uso de **TLS/SSL** em ambientes produtivos

---

# 9. Verificação da Conexão

Após iniciar a aplicação:

1. Abrir o **MongoDB Compass**
2. Conectar ao servidor
3. Verificar se o database **sfg** foi criado
4. Conferir as collections criadas pela aplicação

---

# 10. Conclusão

A integração entre **Spring Boot** e **MongoDB** é simplificada através do **Spring Data MongoDB**, permitindo configuração centralizada no arquivo `application.yaml`.

O uso do **MongoDB Compass** facilita o gerenciamento do banco de dados, visualização de documentos e administração de usuários.















