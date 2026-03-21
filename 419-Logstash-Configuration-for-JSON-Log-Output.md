Nesta aula, foi configurado o output de logs em JSON utilizando Logstash.

### Explicação Didática

O objetivo aqui é:

* Padronizar logs em JSON
* Facilitar integração com ferramentas de observabilidade

### Componentes envolvidos

* Logback (logging padrão do Spring Boot)
* Logstash (agregação de logs)
* `logstash-logback-encoder` (gera JSON)

### Configuração

Criar arquivo:

`logback-spring.xml`

```xml
<configuration>
    <appender name="jsonConsoleAppender" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="net.logstash.logback.encoder.LogstashEncoder" />
    </appender>

    <root level="INFO">
        <appender-ref ref="jsonConsoleAppender" />
    </root>
</configuration>
```

### Problema encontrado

Inicialmente:

* O JSON do Logbook era exibido como string escapada

### Solução

Adicionar dependência:

```xml
<artifactId>logbook-logstash</artifactId>
```

E configurar um `@Configuration` com um formatter JSON adequado.

### Resultado

* Logs passam a ser JSON válido
* Campos tornam-se pesquisáveis
* Possível realizar consultas por:
  * URL
  * Status
  * Correlation ID

### Importância em produção

Logs estruturados permitem:

* _Troubleshooting_ eficiente
* Auditoria
* Observabilidade avançada