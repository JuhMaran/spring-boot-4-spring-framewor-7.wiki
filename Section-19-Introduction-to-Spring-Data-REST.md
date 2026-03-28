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

### Buscar por UPC

```
/findByUpc
````

## 📦 Exemplo

```bash
curl /api/v1/beer/search/findByUpc?upc=0631234200036
````

## ⚙️ Implementação

```java
Page<Beer> findAllByBeerStyle(BeerStyleEnum beerStyle, Pageable pageable);
```

➡️ Spring gera automaticamente o endpoint.

# 🔄 Operações HTTP

## 🟢 CREATE

```http
POST /api/v1/beer
````

## 🔵 READ

```http
GET /api/v1/beer
```

## 🟡 UPDATE

```http
PUT /api/v1/beer/{id}
PATCH /api/v1/beer/{id}
```

## 🔴 DELETE

```http
DELETE /api/v1/beer/{id}
```

## ⚠️ Observação

* Não há Controllers
* Tudo é exposto automaticamente

# 🏷️ ETag e Versionamento

## 📌 @Version

```java
@Version
private Long version;
```

## 🔐 ETag Header

O Spring usa o campo `version` para gerar o **ETag**.

## 📡 Exemplo

```
ETag: "1"
```

## 🔄 Controle de concorrência

### Atualização segura:

```http
If-Match: "1"
```

## ❗ Benefício

Evita sobrescrita de dados simultâneos.

# 📘 API Profile

## 📌 Endpoint

```
/profile
```

## 🎯 Função

Descreve:

- Estrutura da API
- Entidades
- Metadados

## 📡 Exemplo

```
/profile/beers
```

## 🧠 Uso

- Documentação automática
- Integração com ferramentas

# ⚡ Bootstrap de Dados

## 📌 Classe

BeerLoader

## 🎯 Objetivo

Popular o banco automaticamente ao iniciar a aplicação.

## ⚙️ Implementação

```java
@Component
public class BeerLoader implements CommandLineRunner
```

## 🔁 Execução

* Executa no startup
* Insere registros se banco estiver vazio

## 📊 Resultado

* 30 registros de cerveja

# 🚀 Melhorias Futuras

## 📦 API

- [ ] Adicionar Swagger (OpenAPI)
- [ ] Criar DTOs
- [ ] Implementar validações avançadas

## 🧪 Testes

- [ ] Testes unitários
- [ ] Testes de integração

## 🔐 Segurança

- [ ] Spring Security
- [ ] Autenticação JWT

## 📊 Observabilidade

- [ ] Logs estruturados
- [ ] Métricas com Actuator



























