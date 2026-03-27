### Problema

- Pod em estado `CrashLoopBackOff`
- Falha de conexão com MySQL

### Causa

Uso de `ClusterIP` gerando um “salto” de rede:

- Service → ClusterIP → Pod

### Solução

Configurar:

```yaml
clusterIP: None
```

Isso cria um **Headless Service**, permitindo acesso direto ao Pod.

### Resultado

- Comunicação direta com MySQL
- Aplicação inicializa corretamente