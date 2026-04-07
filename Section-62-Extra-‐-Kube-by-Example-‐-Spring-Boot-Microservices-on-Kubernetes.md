# Seção 62: Extra - Kubernetes na Prática - Microservices Spring Boot no Kubernetes

## 550. KBE - Introdução ao Curso

Gostaria de dar as boas-vindas a este curso de Kubernetes na prática com microservices Spring Boot executando dentro do Kubernetes.

O Kubernetes fornece diversas capacidades importantes. Neste curso, será apresentado um exemplo mais realista. Foram criados microservices Spring Boot simulando uma cervejaria.

O objetivo é trabalhar com três microservices que necessitam de um banco de dados MySQL para persistência. Eles também se comunicam utilizando JMS e, adicionalmente, será implementado logging centralizado utilizando Filebeat, Elasticsearch e Kibana para visualização dos logs.

A aplicação será configurada completamente dentro de um ambiente Kubernetes. Este é um cenário bastante próximo do mundo real, envolvendo múltiplos microservices, serviços de suporte e logging centralizado.

Inicialmente, será feita a configuração do ambiente de desenvolvimento. Em seguida, nas próximas seções, será realizado o deploy dos microservices Spring Boot no Kubernetes.

## 551. KBE - Configurando o Ambiente de Desenvolvimento

Neste vídeo, será abordada a configuração do ambiente de desenvolvimento.

### Ambiente de Desenvolvimento

* Sistema operacional: macOS, Windows ou Linux
* Memória: mínimo de 8 GB (recomendado 16 GB ou mais)
* Java 11 ou superior
  * Oracle Java ou OpenJDK
  * Necessário ter o JDK instalado
* Docker Engine 20.10.0 ou superior

### Ferramentas de Build

* Maven 3.6.0 ou superior
  * Preferencialmente instalado para uso via linha de comando

### Verificação do Ambiente

* Verificar Java: `java -version`
* Verificar JDK: `javac -version`
* Verificar Maven: `mvn -v`
* Verificar Docker: `docker ps`

### IDE - IntelliJ Ultimate

* Utilizado no curso, mas não obrigatório
* Código compatível com qualquer IDE
* Alternativas gratuitas:
  * Eclipse
  * NetBeans
  * STS

### Kubernetes

* Necessário acesso a um cluster Kubernetes
* Opções:
  * OpenShift Playground (online)
  * Docker Desktop (mais simples)
  * Minikube (baseado em VM)
  * Kind (baseado em Docker)
* `kubectl` configurado para acesso ao cluster

## 552. KBE - Habilitando Kubernetes no Docker Desktop

Para habilitar o Kubernetes no Docker Desktop:

1. Acesse as configurações (Preferences)
2. Vá até a aba Kubernetes
3. Marque a opção **Enable Kubernetes**
4. Clique em **Apply and Restart**

Após alguns minutos, o cluster Kubernetes de nó único será inicializado.

### Comandos importantes

```bash
kubectl config get-contexts
```

Lista os contextos disponíveis no Kubernetes.

```bash
kubectl config use-context docker-desktop
```

Define o contexto ativo.

```bash
kubectl get nodes
```

Lista os nós do cluster.

## 553. KBE - Introdução aos Microservices Spring Boot no Kubernetes

Neste curso serão utilizados quatro microservices Spring Boot que simulam uma cervejaria:

* Visualização de cervejas
* Cadastro e remoção
* Controle de estoque
* Processamento de pedidos

O foco não é o desenvolvimento dos microservices, mas sim o deploy no Kubernetes.

## 554. KBE - Visão Geral dos Microservices

### Tecnologias Utilizadas

* Spring Boot
* Spring Cloud
* JPA / Hibernate
* MySQL
* JMS (ActiveMQ)
* Kubernetes
* Docker
* Elasticsearch, Kibana, Filebeat

### Microservices

* **Beer Inventory Service**
  * API REST para estoque
  * JMS para atualização de estoque
* **Beer Service**
  * CRUD de cervejas
  * Geração de produção (brew)
* **Beer Order Service**
  * Gerenciamento de pedidos
  * Serviço “Tasting Room” gera demanda
* **Inventory Failover Service**
  * Retorna estoque padrão (999) em caso de falha

### Configuração Original

* API Gateway + Eureka
* Spring Cloud Config
* MySQL individual por serviço
* ActiveMQ

### Alterações para Kubernetes

* Remoção do Eureka (Kubernetes faz service discovery)
* Remoção do Spring Cloud Config
* Uso de uma única instância MySQL
* Uso de um único repositório GitHub

## 555. KBE - Revisão do Código Fonte

* Projeto multi-módulo Maven
* Plugin Fabric8 para criação de imagens Docker
* Serviços independentes:
  * beer-service
  * inventory-service
  * order-service
  * inventory-failover
* Gateway separado
* Docker Compose para ambiente completo

## 556. KBE - Executando Serviços com Docker Compose

### Comando principal

```bash
docker compose -f compose-local.yml up -d
```

**Explicação:**

* `-f`: define o arquivo
* `up`: inicia os containers
* `-d`: modo detached (background)

### Parar serviços

```bash
docker compose -f compose-local.yml down
```

## 557. KBE - Introdução aos Serviços de Infraestrutura

Serviços necessários:

* MySQL (persistência)
* JMS (ActiveMQ)

## 558. KBE - Serviço MySQL

### Criar deployment

```bash
kubectl create deployment mysql --image=mysql:5.7 --dry-run=client -o yaml > mysql-deployment.yml
```

### Aplicar deployment

```bash
kubectl apply -f mysql-deployment.yml
```

### Criar service

```bash
kubectl create service clusterip mysql --tcp=3306:3306 --dry-run=client -o yaml > mysql-service.yml
```

### Aplicar service

```bash
kubectl apply -f mysql-service.yml
```

## 559. KBE - Serviço JMS

### Deployment

```bash
kubectl create deployment jms --image=vromero/activemq-artemis --dry-run=client -o yaml > jms-deployment.yml
```

### Service

```bash
kubectl create service clusterip jms --tcp=8161:8161 --tcp=61616:61616 --dry-run=client -o yaml > jms-service.yml
```

## 560–564. Deploy dos Microservices

Para cada microservice:

### Passos

1. Criar deployment
2. Editar YAML com variáveis de ambiente
3. Aplicar deployment
4. Criar service
5. Aplicar service

### Exemplo

```bash
kubectl create deployment inventory-service --image=springframeworkguru/kbe-brewery-inventory-service --dry-run=client -o yaml > inventory-deployment.yml
```

```bash
kubectl apply -f inventory-deployment.yml
```

```bash
kubectl create service clusterip inventory-service --tcp=8082:8082 --dry-run=client -o yaml > inventory-service.yml
```

## 565. Readiness e Liveness Probes

### Configuração

* Readiness: verifica se o serviço está pronto
* Liveness: verifica se está saudável

Endpoints:

* `/actuator/health/readiness`
* `/actuator/health/liveness`

## 566. Graceful Shutdown

### Configuração Spring Boot

```yaml
server.shutdown=graceful
```

### Configuração Kubernetes

```yaml
lifecycle:
  preStop:
    exec:
      command: ["sh", "-c", "sleep 10"]
```

## 567. Kubernetes Ingress

* Permite entrada de tráfego no cluster
* Pode usar:
  * NGINX
  * AWS Load Balancer
  * Google Cloud

Neste curso:

* Spring Cloud Gateway será usado como ingress

## 568. Spring Cloud Gateway

### Deployment

```bash
kubectl create deployment gateway --image=springframeworkguru/kbe-brewery-gateway --dry-run=client -o yaml > gateway-deployment.yml
```

### Service (NodePort)

```bash
kubectl create service nodeport gateway --tcp=9090:9090 --dry-run=client -o yaml > gateway-service.yml
```

## 569. Removendo Recursos

```bash
kubectl delete -f gateway-deployment.yml
kubectl delete -f gateway-service.yml
```

## 570–574. Logging Centralizado

### Stack

* Elasticsearch (armazenamento)
* Kibana (visualização)
* Filebeat (coleta)
* Spring Cloud Sleuth (trace)

### Elasticsearch

```bash
kubectl create deployment elasticsearch --image=docker.elastic/elasticsearch/elasticsearch:7.12.1 --dry-run=client -o yaml > elasticsearch-deployment.yml
```

```bash
kubectl create service clusterip elasticsearch --tcp=9200:9200 --dry-run=client -o yaml > elasticsearch-service.yml
```

### Kibana

```bash
kubectl create deployment kibana --image=docker.elastic/kibana/kibana:7.12.1 --dry-run=client -o yaml > kibana-deployment.yml
```

```bash
kubectl create service nodeport kibana --tcp=5601:5601 --dry-run=client -o yaml > kibana-service.yml
```

## 574. Filebeat

* Coleta logs dos containers
* Envia para Elasticsearch
* Usa ConfigMap e DaemonSet
* Configurado para capturar apenas logs dos microservices

## Resumo dos Principais Conceitos

* Deploy de microservices Spring Boot no Kubernetes
* Uso de Docker como base
* Service Discovery nativo do Kubernetes
* Configuração via YAML
* Uso de MySQL e JMS como infraestrutura
* Implementação de:
  * Readiness/Liveness probes
  * Graceful shutdown
* Exposição via Gateway (NodePort)
* Logging centralizado com ELK Stack
* Rastreamento distribuído com Spring Cloud Sleuth

## Passo a Passo Geral de Configuração

1. Configurar ambiente (Java, Maven, Docker, Kubernetes)
2. Subir infraestrutura:
   * MySQL
   * JMS
3. Deploy dos microservices:
   * Inventory
   * Beer
   * Order
   * Failover
4. Configurar Gateway
5. Configurar probes e shutdown
6. Configurar logging:
   * Elasticsearch
   * Kibana
   * Filebeat
7. Testar via API Gateway
8. Monitorar logs no Kibana
