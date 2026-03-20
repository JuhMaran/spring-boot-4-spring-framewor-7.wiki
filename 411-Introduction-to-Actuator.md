
Neste vídeo, apresento uma introdução ao `Spring Boot Actuator`.

O slogan do `Spring Boot Actuator` é *Production Ready Features*.

O termo *actuator* vem da manufatura e refere-se a um dispositivo mecânico utilizado para mover ou controlar algo. Atuadores podem gerar um grande movimento a partir de uma pequena mudança. É interessante a escolha desse nome pelo time do Spring.

O `Spring Boot Actuator` é um conjunto de *endpoints* que permite monitorar e gerenciar sua aplicação via HTTP ou JMX.

### O que é abordado nesta aula (explicação didática)

O instrutor apresenta o Actuator como uma camada de observabilidade da aplicação. Em outras palavras, ele adiciona endpoints prontos que expõem informações internas da aplicação em execução, permitindo:

* Diagnóstico
* Monitoramento
* Operação em produção

Isso é essencial em ambientes modernos distribuídos e containerizados.

---

### Spring Boot Actuator

* `Spring Boot Actuator` — *Production Ready Features*
* Definição de Actuator:
  * “Um atuador é um dispositivo mecânico utilizado para mover ou controlar algo, capaz de gerar grande movimento a partir de pequenas mudanças.”
* O `Spring Boot Actuator` fornece endpoints para monitoramento e gerenciamento via HTTP ou JMX

### O que você pode fazer com Spring Boot Actuator?

* Monitorar a saúde de:
  * Aplicação
  * Conexões de banco de dados
  * Métricas de memória
  * Espaço em disco
* Alterar níveis de log
* Habilitar *Graceful Shutdown*
* Obter diversas métricas de execução
* Visualizar eventos de auditoria
* Rastrear requisições (*request tracing*)
* Registrar trocas HTTP
* Integrar com ferramentas como:
  * Datadog
  * Atlas
  * Prometheus

### Spring Boot Actuator - Health

* O endpoint `/actuator/health` é o único habilitado por padrão
* Com `Spring Security`, é necessário configurar sua exposição
* É muito útil em ambientes de deploy com *health checks*:
  * `Docker Compose`
  * `Elastic Beanstalk`
  * `Kubernetes`

### Spring Boot Actuator - Suporte ao Kubernetes

* O Actuator possui dois *probes* adicionais:
  * **Readiness**
    * Retorna HTTP `503` até a aplicação estar pronta
  * **Liveness**
    * Retorna HTTP `200` quando a aplicação está pronta para receber tráfego

### Explicação didática

O instrutor destaca um ponto crítico em ambientes com `Kubernetes`:

* Aplicações Spring podem levar tempo para inicializar (30s ou mais)
* Durante esse período:
  * `readiness` indica: “ainda não estou pronto”
  * `liveness` indica: “estou vivo e funcional”

Isso evita:

* Encerramento prematuro do container
* Falsos negativos em health checks






















