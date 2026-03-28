## 504. Structured Logging

Neste vídeo, vamos analisar os novos recursos de **structured logging** disponíveis no Spring Boot. Essa funcionalidade será introduzida na versão 3.4.0 do Spring Boot, sendo um recurso totalmente novo nessa release.

Vou iniciar criando um novo projeto Spring Boot. Nomeamos como *structured logging*, utilizando Java e o gerenciador de dependências Maven. Para a versão do Java, utilizamos o Java 21, por ser uma versão LTS mais recente.

Uma observação importante: se você estiver utilizando um Mac com processadores da linha M (Apple Silicon), certifique-se de utilizar uma JVM compatível com arquitetura ARM, pois isso proporciona uma execução significativamente mais rápida.

Na configuração do projeto:

* Incluímos a dependência do Spring Web
* Opcionalmente adicionamos o Project Lombok
* Selecionamos a versão 3.4.0 (Release Candidate), que já possui comportamento estável para os recursos demonstrados

O projeto é gerado a partir do Start.spring.io (integrado ao IntelliJ).

## Estrutura Inicial e Geração de Logs

Criamos um novo pacote (por exemplo, `logstuff`) e uma classe utilitária que será executada na inicialização da aplicação.

Essa classe:

* É anotada com `@Component`
* Utiliza o Lombok para injetar um logger automaticamente
* Gera logs em diferentes níveis: `trace`, `debug`, `info`, `warn` e `error`

Ao executar a aplicação, observamos o comportamento padrão do Spring Boot:

* O framework utiliza o **Logback** como logger padrão
* O nível de log padrão é `INFO`
* Portanto, logs `trace` e `debug` não são exibidos por padrão
* Apenas `info`, `warn` e `error` aparecem no console

## Ativando Structured Logging

Para habilitar o structured logging com formato padrão, utilizamos a propriedade:

```
logging.structured.format.console=ecs
```

Ao executar novamente a aplicação:

* A saída de logs passa a ser exibida em formato **JSON**
* O formato segue o padrão **Elastic Common Schema (ECS)**

## Formatos Suportados

O Spring Boot 3.4 oferece suporte nativo (out-of-the-box) a três formatos principais:

### 1. ECS (Elastic Common Schema)

* Formato JSON padronizado para integração com ferramentas do ecossistema Elastic

### 2. Logstash

* Também em JSON
* Estrutura levemente diferente do ECS
* Amplamente utilizado em pipelines de observabilidade

### 3. GELF (Graylog Extended Log Format)

* Utilizado pelo Graylog
* Outro padrão estruturado para logs

Não é necessário adicionar dependências extras para utilizar esses formatos — o suporte já está embutido no Spring Boot.

## Saída de Logs em Arquivo

Também é possível direcionar logs para arquivos, por exemplo:

```
logging.structured.format.file=gelf
```

É possível inclusive utilizar formatos diferentes:

* Um para o console
* Outro para arquivos

Apesar de ser possível, esse tipo de configuração não é comum, mas pode ser útil em cenários específicos.

## Customização de Structured Logging

O Spring Boot permite alto nível de customização. É possível criar um formato totalmente personalizado.

### Exemplo: Logger de Key-Value

Criamos uma classe customizada (por exemplo, `KeyValueLogger`) que recebe um `LoggingEvent` e retorna uma string formatada em pares chave-valor.

Depois, configuramos no `application.properties`:

```
logging.structured.format.console=com.seupacote.KeyValueLogger
```

Ao reiniciar a aplicação:

* Os logs passam a ser exibidos no formato personalizado definido
* Cada linha contém pares chave-valor conforme implementado

## Customização com JSON

Também é possível criar um logger customizado em JSON:

* Implementamos uma classe (por exemplo, `JsonLogger`)
* Construímos manualmente o payload JSON
* Utilizamos métodos para serializar corretamente o evento (`writeEventAsString`, por exemplo)

Importante:

* Não é necessário registrar essa classe como um bean no contexto do Spring
* Basta informar o nome da classe na propriedade de configuração

Exemplo:

```
logging.structured.format.console=com.seupacote.JsonLogger
```

Ao executar novamente:

* O log será exibido conforme o JSON customizado definido

## Explicação Didática (Visão de Professor)

O conceito de **structured logging** representa uma evolução significativa em relação ao logging tradicional baseado em texto.

### Logging Tradicional

* Baseado em strings
* Difícil de parsear automaticamente
* Complicado para integração com ferramentas de observabilidade

### Structured Logging

* Baseado em dados estruturados (geralmente JSON)
* Cada campo é identificável (ex: timestamp, level, message, service)
* Facilita:
  * Indexação
  * Busca
  * Monitoramento
  * Análise automatizada

### Vantagens principais:

* Integração direta com ferramentas como Elastic, Graylog e Logstash
* Melhor suporte para observabilidade moderna (logs, métricas, tracing)
* Facilidade para análise em ambientes distribuídos (microservices)

## Conclusão

O structured logging no Spring Boot 3.4.0:

* Está disponível nativamente (sem dependências extras)
* Suporta múltiplos formatos padrão (ECS, Logstash, GELF)
* Permite customização completa
* Oferece grande flexibilidade para diferentes cenários

Na maioria dos casos, os formatos padrão serão suficientes. Porém, caso necessário, o framework permite total controle para criação de formatos personalizados, incluindo payloads JSON específicos.
