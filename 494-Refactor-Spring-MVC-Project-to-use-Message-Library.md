### Passos Realizados

1. Adicionar dependência da biblioteca compartilhada no `pom.xml`
2. Garantir execução de `mvn install` previamente
3. Remover classes locais duplicadas
4. Atualizar imports para novos pacotes

### Ajustes no IntelliJ

- Habilitar *auto import*
- Atualizar referências automaticamente

### Build

Executar:

```bash
mvn clean compile
```

Evita inconsistências após refatoração.