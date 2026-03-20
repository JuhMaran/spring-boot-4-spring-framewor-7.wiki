Para habilitar os *probes* do Kubernetes:

Configuração em `application.properties` ou `application.yaml`:

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
  health:
    readinessstate:
      enabled: true
    livenessstate:
      enabled: true
```

### Explicação didática

O instrutor demonstra:

* Como ativar `readiness` e `liveness`
* Como testar via Postman
* Comportamento durante o startup:
  * Inicialmente: sem resposta
  * Depois: `UP`

Existe uma pequena janela onde o status pode ser:

* `INITIALIZING` ou similar

Isso ocorre enquanto o `DispatcherServlet` e o servidor (ex: Tomcat) estão sendo inicializados.
