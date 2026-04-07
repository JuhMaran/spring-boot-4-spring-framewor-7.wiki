*Spring Boot no Kubernetes*

## 536. KBE - Introdução ao Curso

Gostaria de dar as boas-vindas a este curso Kubernetes by Example. Neste curso, vamos mostrar como pegar uma aplicação Spring Boot e executá-la no Kubernetes.

Há uma série de etapas necessárias ao executar aplicações Spring. Naturalmente, precisamos expor portas, executar em Docker, containerizar a aplicação, inicializá-la no Kubernetes e realizar o deploy no Kubernetes. Além disso, há vários outros aspectos, como variáveis de ambiente, entre outros. Tudo isso será abordado neste curso.

Este é um exemplo bastante simples. O objetivo do curso é fazer com que você tenha sucesso ao pegar uma aplicação Spring Boot simples, executá-la localmente e permitir que seu ambiente Kubernetes acesse essa aplicação e obtenha informações de uma API REST.

O primeiro passo é configurar o ambiente. Nas próximas aulas, vamos abordar o que você precisa ter rodando localmente no seu sistema, incluindo o Kubernetes. Existem algumas formas diferentes de fazer isso, que serão cobertas nesta seção. Em seguida, começaremos a analisar a aplicação Spring Boot e como podemos realizar o deploy dela utilizando Kubernetes.

## 537. KBE - Configurando Seu Ambiente de Desenvolvimento

Neste vídeo, vamos falar sobre a configuração do ambiente de desenvolvimento.

Para desenvolvimento em Java, você pode usar qualquer sistema operacional — macOS, Windows ou Linux. Recomenda-se no mínimo 8 GB de memória RAM, sendo ideal 16 GB ou mais, devido ao consumo de memória de aplicações Java e IDEs.

Utilizaremos Java 11 ou superior. Você pode usar Oracle Java ou OpenJDK — a escolha é sua. Certifique-se de ter o JDK instalado.

Recomenda-se Docker Engine 20.10.0 ou superior.

Quanto às ferramentas de build, utilizaremos Maven versão 3.6.0 ou superior. Idealmente, ele deve estar instalado para uso via linha de comando. Para dúvidas, consulte a documentação oficial do Apache Maven, pois a configuração pode variar conforme o sistema operacional.

### Verificação do ambiente

- Verifique se o Java está instalado: `java -version`
- Verifique se o JDK está instalado: `javac -version`
- Verifique o Maven: `mvn -v`
- Verifique o Docker: `docker ps`

### IDE

Os exemplos do curso utilizam IntelliJ Ultimate (produto pago), mas não é obrigatório.

Todo o projeto utiliza Maven, que é suportado por IDEs gratuitas como Eclipse e NetBeans.

Também é possível trabalhar apenas com editor de texto e linha de comando.

### Kubernetes

Você precisará de acesso a um cluster Kubernetes.

Opções:

- OpenShift Playground (online, gratuito por tempo limitado)
- Execução local:
    - Docker Desktop (mais simples)
    - minikube (baseado em VM)
    - kind (baseado em Docker)

É necessário ter o `kubectl` configurado para acessar o cluster.

## Configurando Seu Ambiente de Desenvolvimento (Slide da aula 357)

### Ambiente de Desenvolvimento

- Qualquer OS compatível com desenvolvimento Java (macOS, Windows, Linux)
- 8 GB RAM (16 GB+ recomendado)
- Java 11 ou superior
    - Oracle Java ou OpenJDK
    - JDK obrigatório
- Docker Engine 20.10.0 ou superior

### Ferramentas de Build

- Maven 3.6.0 ou superior
    - Preferencialmente instalado para uso via CLI

### Verificação do Ambiente

- `java -version`
- `javac -version`
- `mvn -v`
- `docker ps`

### IDE - IntelliJ Ultimate

- Utilizado no curso
- Não obrigatório
- Código é independente de IDE
- Alternativas gratuitas: STS, Eclipse, NetBeans

### Kubernetes

- Necessário acesso a cluster Kubernetes
- OpenShift Playground disponível online
- Execução local:
    - Docker Desktop
    - minikube
    - kind
- `kubectl` configurado

## 538. KBE - Habilitando Kubernetes no Docker Desktop

Neste vídeo, veremos como configurar o Kubernetes utilizando Docker Desktop.

Acesse as preferências do Docker Desktop. No macOS (ou Windows), há uma aba chamada Kubernetes.

Basta habilitar a opção **Enable Kubernetes**. A opção de exibir containers do sistema pode permanecer desativada.

O Docker Desktop cria um cluster Kubernetes de nó único. Após clicar em **Apply and Restart**, o sistema levará alguns minutos para iniciar, pois irá baixar e iniciar containers necessários.

Após a inicialização, o Kubernetes estará disponível no sistema.

Caso existam múltiplos contextos configurados:

```bash
kubectl config get-contexts
kubectl config use-context docker-desktop
kubectl get nodes
```

## 539. KBE - Introdução ao Deploy no Kubernetes

Agora que o ambiente está configurado, vamos realizar o deploy da aplicação Spring Boot no Kubernetes.

Nesta seção:

- Deploy da aplicação
- Definição de um Service
- Acesso à aplicação via Kubernetes

A aplicação já estará containerizada, e utilizaremos Kubernetes para executá-la.

## 540. KBE - Criando Deployment

Vamos realizar o deploy da aplicação.

A imagem já está publicada no Docker Hub, então pode ser utilizada diretamente.

Para gerar o YAML:

```bash
kubectl create deployment kbe-rest \
  --image=juliane123/kbe-rest-brewery \
  --dry-run=client -o yaml > deployment.yml
```

Aplicar o deployment:

```bash
kubectl apply -f deployment.yml
kubectl get all
```

Resultado:

- Um Pod em execução
- Um Deployment ativo

## 541. KBE - Criando Service

Criando o Service:

```bash
kubectl create service clusterip kbe-rest \
  --tcp=8080:8080 \
  --dry-run=client -o yaml > service.yml
```

Aplicar:

```bash
kubectl apply -f service.yml
kubectl get all
```

O Service recebe um ClusterIP e expõe a porta 8080.

## 542. KBE - Port Forwarding

O cluster Kubernetes possui uma rede interna isolada.

Para acessar externamente:

```bash
kubectl port-forward service/kbe-rest 8080:8080
```

Teste:

```bash
curl http://localhost:8080/actuator/health
```

Ou via Postman:

```
http://localhost:8080/api/v1/beer
```

## 543. KBE - Encerrando Services e Deployments

Remover recursos:

```bash
kubectl delete service kbe-rest
kubectl delete deployment kbe-rest
kubectl get all
docker ps
```

## 544. KBE - Expondo Services

Alterar no `service.yml`:

```yaml
type: ClusterIP → type: NodePort
```

Aplicar:

```bash
kubectl apply -f deployment.yml
kubectl apply -f service.yml
kubectl get all
```

A porta será exposta via NodePort:

```
http://localhost:<porta-gerada>
```

## 545. KBE - Acessando Logs

Via Docker:

```bash
docker logs -f <CONTAINER_ID>
```

Via Kubernetes:

```bash
kubectl logs --tail=20 <pod>
kubectl logs -f <pod>
kubectl logs <pod>
```

## 546. KBE - Definindo Variáveis de Ambiente

Exemplo para alterar nível de log:

```yaml
env:
  - name: LOGGING_LEVEL_GURU_SPRINGFRAMEWORK_SFGRESTBREWERY
    value: "info"
```

Aplicar:

```bash
kubectl apply -f deployment.yml
```

## 547. KBE - Readiness Probe

Configuração:

```yaml
env:
  - name: MANAGEMENT_ENDPOINT_HEALTH_PROBES_ENABLED
    value: "true"
  - name: MANAGEMENT_HEALTH_READINESSSTATE_ENABLED
    value: "true"

readinessProbe:
  httpGet:
    port: 8080
    path: /actuator/health/readiness
```

## 548. KBE - Liveness Probe

Configuração:

```yaml
env:
  - name: MANAGEMENT_HEALTH_LIVENESSSTATE_ENABLED
    value: "true"

livenessProbe:
  httpGet:
    port: 8080
    path: /actuator/health/liveness
```

## 549. KBE - Graceful Shutdown

Configuração:

```yaml
env:
  - name: SERVER_SHUTDOWN
    value: "graceful"

lifecycle:
  preStop:
    exec:
      command: ["sh", "-c", "sleep 10"]
```

















