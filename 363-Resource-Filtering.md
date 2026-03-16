## Resource Filtering

**Resource Filtering** é um recurso do Maven que permite substituir valores em arquivos de configuração durante o processo de build.

No Spring Boot, isso pode ser usado para externalizar propriedades.

Exemplo:

```yaml
issuer-uri: @jwt-uri@
```

Durante o build, Maven substituirá:

```
@jwt-uri@
```

pelo valor definido no `pom.xml`.

## Configuração no `pom.xml`

```xml
<properties>
    <jwt-uri>http://localhost:9000</jwt-uri>
</properties>
```

Durante o build:

```bash
mvn package
```

o valor será substituído no artefato final.

## Resultado após o build

Arquivo final:

```yaml
issuer-uri: http://localhost:9000
```

## Observação importante

Esse mecanismo **não deve ser utilizado para dados sensíveis**, como:

* senhas
* tokens
* credenciais de banco

Para isso existem soluções como:

* Spring Cloud Config
* Vault
* variáveis de ambiente