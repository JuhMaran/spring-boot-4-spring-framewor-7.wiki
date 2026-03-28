# 🍺 SDJPA - Wiki

Bem-vindo à documentação do projeto **Spring Data REST com JPA**.

## 📌 Objetivo

Documentar a implementação prática da seção:

**Introduction to Spring Data REST**

## 📚 Conteúdo

- Overview do projeto
- Arquitetura
- Funcionamento do Spring Data REST
- Endpoints e operações HTTP
- Versionamento com ETag
- API Profile
- Queries customizadas
- Dados iniciais (bootstrap)

# 📌 Overview

## 🧠 O que é Spring Data REST?

O **Spring Data REST** expõe automaticamente repositórios JPA como APIs REST.

### ✔ Sem Spring Data REST
- Criar Controller manualmente
- Mapear endpoints
- Serializar respostas

### ✔ Com Spring Data REST
- Apenas Repository
- Endpoints automáticos
- Padrão HAL (HATEOAS)

## 🎯 Objetivo do Projeto

Demonstrar:

- Exposição automática de endpoints
- Uso de paginação
- Queries derivadas
- Operações CRUD via HTTP

## 🧱 Stack

- Spring Boot 4
- Spring Data JPA
- Spring Data REST
- H2 Database

# 🏗️ Arquitetura

## 📊 Visão Geral

```mermaid
graph TD
    Client --> SDR[Spring Data REST]
    SDR --> Repo[BeerRepository]
    Repo --> JPA[JPA/Hibernate]
    JPA --> DB[(H2 Database)]
    Bootstrap --> Repo
```

## 📌 Componentes

### 🔹 Repository

* Interface principal
* Expõe endpoints automaticamente

### 🔹 Entity

* Representa tabela no banco

### 🔹 Bootstrap

* Carrega dados iniciais

## ❗ Importante

Não existe camada de Controller.

➡️ O Spring Data REST assume esse papel automaticamente.

# 🌐 Spring Data REST

## 📦 Dependência

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-rest</artifactId>
</dependency>
```

## ⚙️ Configuração Base Path

```yaml
spring:
  data:
    rest:
      base-path: /api/v1
```

## 🔗 Customização de Endpoint

```java
@RepositoryRestResource(path = "beer")
```

➡️ Resultado:

```
/api/v1/beer
```

## 📦 Resposta padrão

Formato:

* HAL (Hypermedia)
* Links (_links)
* Embedded resources

# 📊 Endpoints

## 📌 Principais endpoints

| Método | Endpoint | Descrição |
|--------|--------|----------|
| GET | /api/v1/beer | Lista |
| GET | /api/v1/beer/{id} | Detalhe |
| POST | /api/v1/beer | Criar |
| PUT | /api/v1/beer/{id} | Atualizar |
| PATCH | /api/v1/beer/{id} | Atualizar parcial |
| DELETE | /api/v1/beer/{id} | Remover |

## 📄 Paginação

```
/api/v1/beer?page=0&size=20
```

## 🔗 Navegação HATEOAS

- self
- next
- prev
- search

# 🔍 Queries e Search

## 📌 Endpoint base

```
/api/v1/beer/search
```

## 🔎 Queries disponíveis

### Buscar por nome

```
/findAllByBeerName
```

### Buscar por estilo

```
/findAllByBeerStyle
```














