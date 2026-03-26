Nesta etapa, adicionamos novos serviços ao `compose.yaml`.

### Conceitos importantes

* `depends_on`: controla a ordem de inicialização
* Containers aguardam dependências ficarem disponíveis

```yaml
depends_on:
  - mysql
```

### Explicação didática

O Docker Compose cria automaticamente uma **rede interna**, permitindo comunicação entre serviços usando o nome do serviço como hostname.

Exemplo:

```text
http://auth-server:9000
```

Não é necessário usar `--link`, pois o Compose já resolve isso automaticamente.

### Configuração de variáveis

Duas formas válidas:

**Formato mapa (YAML):**

```yaml
environment:
  SPRING_PROFILES_ACTIVE: localmysql
```

**Formato lista:**

```yaml
environment:
  - SPRING_PROFILES_ACTIVE=localmysql
```