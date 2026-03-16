## 354. Troubleshooting Spring Cloud Gateway

Nesta aula discutiremos técnicas de **debugging e troubleshooting** ao trabalhar com **Spring Cloud Gateway**.

Na prática, durante a configuração de **rotas (routes)** e **predicates**, é bastante comum ocorrerem erros de configuração. Muitas vezes o Gateway simplesmente retorna um erro HTTP e não fica imediatamente claro qual é a causa do problema.

Para facilitar esse processo de diagnóstico, o Spring Cloud Gateway oferece mecanismos de **tracing e logging detalhado**, permitindo visualizar o tráfego HTTP que está passando pelo Gateway.

## Habilitando Wiretap para Debugging

Uma das ferramentas mais úteis para depuração é o recurso chamado **wiretap**.

O **wiretap** permite capturar e registrar no log os dados que estão sendo transmitidos entre o cliente e o servidor. Em outras palavras, ele mostra exatamente **o que está trafegando pela conexão HTTP**.

Esse recurso é suportado pelo **Reactor Netty**, que é a infraestrutura de rede utilizada pelo Gateway.

Para habilitar esse recurso, é necessário ativar o wiretap tanto no **HTTP Server** quanto no **HTTP Client**.

Conceitualmente, essa configuração faz com que o Gateway registre:

* requisições recebidas
* headers HTTP
* métodos HTTP
* payloads
* respostas retornadas

Podemos representar esse fluxo da seguinte forma:

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Backend

    Client->>Gateway: HTTP Request
    Note right of Gateway: Wiretap captura\nrequisição
    Gateway->>Backend: Forward Request
    Note right of Gateway: Wiretap captura\nresposta
    Backend-->>Gateway: HTTP Response
    Gateway-->>Client: Response
```

Com o wiretap ativo, todas essas informações são registradas no **log da aplicação**.

## Configuração do Nível de Log

Ativar o wiretap por si só **não é suficiente**. Também é necessário configurar o **nível de log adequado** para que essas informações sejam exibidas.

Para isso, definimos os níveis de log através da configuração:

```text
logging.level
```

Nesta aula foram configurados os seguintes níveis de log:

* `root` → `error`
* `reactor.netty` → `trace`
* `org.springframework.cloud.gateway` → `trace`
* `org.springframework.http.server.reactive` → `trace`

A configuração do nível `trace` é fundamental porque ele representa **o nível mais detalhado de logging disponível**.

Ordem típica de granularidade de logs:

```
ERROR
WARN
INFO
DEBUG
TRACE
```

Sem o nível `trace`, o tráfego capturado pelo wiretap não será exibido nos logs.

## Analisando os Logs de Wiretap

Após iniciar a aplicação com o **wiretap habilitado**, foi realizada uma requisição utilizando **Postman**.

Nos logs gerados pelo Gateway é possível observar informações detalhadas da comunicação HTTP, incluindo:

* método HTTP (`GET`)
* path da requisição
* versão do protocolo (`HTTP/1.1`)
* headers HTTP
* token de autorização
* user-agent
* payload da resposta

Exemplo de informações visíveis nos logs:

* `Authorization: Bearer <access_token>`
* `Content-Type`
* `User-Agent`
* dados JSON retornados pelo serviço

Embora o formato do log possa parecer difícil de ler inicialmente, ele mostra exatamente **o que está trafegando pela conexão HTTP**, o que é extremamente útil durante o processo de depuração.

## Simulando um Erro de Configuração

Para demonstrar o uso dessas ferramentas, foi introduzido propositalmente um erro na configuração de rota.

O erro consistiu em alterar o **pattern do path**, removendo parte da configuração correta.

Como resultado, ao enviar a requisição:

```
GET /api/v1/beer
```

o Gateway respondeu com:

```
404 Not Found
```

Isso ocorreu porque o Gateway **não encontrou nenhuma rota que correspondesse ao padrão da requisição**.

## Identificando o Problema nos Logs

Com o nível de log configurado como `trace`, os logs exibiram mensagens importantes indicando o problema.

Uma das mensagens observadas foi:

```
Pattern does not match
```

Outra mensagem relevante foi:

```
No route definition found
```

Essas mensagens indicam que:

* o Gateway recebeu a requisição
* porém **nenhuma definição de rota correspondeu ao path solicitado**

Podemos representar essa situação da seguinte forma:

```mermaid
flowchart TD
    Request[Client Request /api/v1/beer]
    Gateway[Spring Cloud Gateway]

    Gateway --> Match{Route Match?}
    Match -->|No| NotFound[404 Not Found]
    Match -->|Yes| Route[Forward to Backend Service]
```

Quando o **predicate de path não corresponde**, o Gateway retorna automaticamente **HTTP 404**.

## Corrigindo o Problema

Ao restaurar a configuração correta do predicate:

```
Path=/api/v1/*
```

o Gateway volta a reconhecer o padrão da requisição e encaminha o tráfego corretamente para o serviço backend.

Assim, a requisição volta a funcionar normalmente.

## Impacto do Logging em Produção

Embora o **wiretap** e o nível de log `trace` sejam extremamente úteis durante o desenvolvimento, essas configurações **não devem ser utilizadas em ambientes de produção**.

Isso ocorre porque:

* geram **grande volume de logs**
* podem impactar a performance da aplicação
* podem expor **informações sensíveis**, como tokens de autenticação

Por esse motivo, no código da aplicação essas configurações foram **comentadas**, permanecendo apenas como referência para uso em cenários de troubleshooting.

## Resumo da Estratégia de Debugging

Para realizar troubleshooting no **Spring Cloud Gateway**, o processo recomendado é:

```mermaid
flowchart TD
    Problem[Erro no Gateway]
    Problem --> EnableWiretap[Habilitar wiretap]
    EnableWiretap --> SetTraceLog[Configurar logging TRACE]
    SetTraceLog --> ReproduceError[Reproduzir requisição]
    ReproduceError --> AnalyzeLogs[Analisar logs]
    AnalyzeLogs --> FixConfig[Corrigir configuração]
```

Esse mecanismo fornece **visibilidade completa do tráfego HTTP**, permitindo identificar rapidamente:

* erros de path
* erros de predicate
* headers incorretos
* problemas de autenticação
* erros de roteamento