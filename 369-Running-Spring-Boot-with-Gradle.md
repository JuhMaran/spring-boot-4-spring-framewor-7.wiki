O plugin do Spring Boot também permite executar a aplicação diretamente pelo Gradle.

Comando:

```bash
./gradlew bootRun
```

Isso inicia a aplicação Spring Boot.

Por padrão, ela ficará disponível em:

```
http://localhost:8080
```

Para interromper:

```
Ctrl + C
```

## Executando com Perfil Spring

Também é possível definir o perfil ativo:

```bash
./gradlew bootRun --args='--spring.profiles.active=dev'
```

Esse comando passa argumentos para a JVM, ativando o profile `dev`.

Isso é muito comum em ambientes com múltiplos perfis:

* `dev`
* `test`
* `qa`
* `prod`