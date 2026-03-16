## 352. Mapeamento de Porta do Servidor

Nesta aula será demonstrado como alterar a **porta do servidor** em que uma aplicação **Spring Boot** está escutando.

Por padrão, aplicações **Spring Boot** iniciam utilizando a porta **8080**. No entanto, nesta seção do curso trabalharemos com **três aplicações diferentes** e, portanto, cada uma delas precisa ser executada em **portas distintas**.

Isso é necessário porque o **Spring Cloud Gateway** será executado na porta **8080**, atuando como ponto central de entrada das requisições. As demais aplicações que representam os serviços da arquitetura precisarão rodar em outras portas para evitar conflitos.

---

## Ajustando a Porta da Aplicação

Para alterar a porta na qual a aplicação será executada, basta configurar a propriedade:

```
server.port
```

Essa propriedade pode ser definida no arquivo de configuração da aplicação, como por exemplo:

* `application.properties`
* `application.yaml`
* arquivos específicos de perfil, como `application-localmysql.yaml`

No exemplo apresentado na aula, a configuração foi feita dentro de um **profile específico**, chamado `localmysql`. Dessa forma, a alteração da porta será aplicada **somente quando esse profile estiver ativo**.

A configuração fica conceitualmente da seguinte forma:

```
server.port = 8081
```

Assim, quando a aplicação iniciar com o profile `localmysql`, ela passará a escutar requisições na porta **8081**.

---

## Conflito de Porta

Durante a inicialização da aplicação, pode ocorrer um erro informando que a porta já está em uso. Esse erro geralmente aparece com mensagens semelhantes a:

```
Failed to start - Port 8081 was already in use
```

Esse problema acontece porque **apenas um processo pode estar associado a uma porta específica ao mesmo tempo**.

Em sistemas operacionais modernos, cada porta TCP/IP pode ser utilizada por **apenas um processo ativo**. Quando duas aplicações tentam utilizar a mesma porta, ocorre um **conflito de binding de porta**, impedindo que a segunda aplicação seja iniciada.

Esse é um problema bastante comum durante o desenvolvimento de aplicações.

---

## Identificando Processos Utilizando uma Porta

Para identificar qual processo está utilizando uma determinada porta, é possível utilizar ferramentas de linha de comando.

Em sistemas **Linux** ou **macOS**, um comando frequentemente utilizado é:

```
lsof -i :8081
```

Esse comando lista os processos que estão utilizando a porta **8081**.

Após identificar o processo, é possível obter informações adicionais utilizando o **PID (Process ID)** retornado pelo comando.

Um fluxo típico de investigação pode ser representado da seguinte forma:

```mermaid
flowchart TD
    Start[Aplicação tenta iniciar] --> CheckPort[Verificar se a porta está em uso]
    CheckPort -->|Porta livre| StartServer[Servidor inicia normalmente]
    CheckPort -->|Porta ocupada| IdentifyProcess[Identificar processo usando a porta]
    IdentifyProcess --> StopProcess[Encerrar processo]
    StopProcess --> RestartServer[Reiniciar aplicação]
```

---

## Exemplo de Conflito com Containers Docker

No exemplo demonstrado na aula, a porta **8081** estava sendo utilizada por um **container Docker** executando uma aplicação relacionada ao **MongoDB**.

Especificamente, tratava-se de um container executando **Mongo Express**, uma interface web utilizada para visualizar dados de uma instância MongoDB.

Ao executar o comando para listar containers ativos (`docker ps`), foi possível identificar o container responsável por ocupar a porta.

Depois disso, o container foi interrompido utilizando um comando de parada do Docker, liberando assim a porta **8081**.

Uma vez que a porta ficou disponível, a aplicação Spring Boot conseguiu iniciar normalmente.

---

## Importância do Gerenciamento de Portas em Arquiteturas com Gateway

Nesta seção do curso, trabalharemos com a seguinte arquitetura:

```mermaid
flowchart LR
    Client[Cliente HTTP] --> Gateway[Spring Cloud Gateway :8080]
    Gateway --> Service1[REST Service A :8081]
    Gateway --> Service2[REST Service B :8082]
    Gateway --> Service3[REST Service C :8083]
```

Nesse modelo:

* O **Spring Cloud Gateway** atua como **ponto único de entrada**.
* Cada microserviço executa em **uma porta diferente**.
* O Gateway é responsável por **rotear as requisições HTTP para o serviço correto**.

Esse tipo de organização é extremamente comum em arquiteturas baseadas em **microserviços**, onde múltiplas aplicações precisam ser executadas simultaneamente no ambiente de desenvolvimento.

---

## Nota de Atualização de Implementação

Na implementação atualizada do ambiente tecnológico:

* **Spring Boot 4.0.3**
* **Spring Framework 7**
* **Java SE 25**
* Configuração baseada em **YAML**

A configuração da porta foi definida no arquivo:

```
application-localmysql.yaml
```

com a seguinte propriedade:

```
server:
  port: 8081
```

Essa abordagem é totalmente compatível com versões modernas do Spring Boot, sendo apenas uma **variação de formato de configuração** em relação ao uso de `application.properties`.
