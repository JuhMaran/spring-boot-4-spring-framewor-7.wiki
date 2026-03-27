## Pods

- Grupo de 1 ou mais containers
- Uso comum: **1 container por pod**
- Escaláveis (0 a N instâncias)
- Distribuídos em nodes

## Services

- Exposição de aplicações rodando em pods
- Pods possuem IPs **não permanentes**
- Services fornecem:
    - Abstração
    - Service discovery
    - Roteamento de tráfego

Exemplo:

- Host: `auth-server`
- Kubernetes resolve via DNS interno

## Representação da Arquitetura

### Single Pod Service

```mermaid
flowchart LR
    A[Pod] <--> B[Service] <--> C[Cluster]
```

### Multiple Pod Service

```mermaid
flowchart LR
    A1[Pod]
    A2[Pod]
    B[Service]
    C[Cluster]

    A1 --> B
    A2 --> B
    B --> C
```

### Gateway e Rest MVC

```mermaid
flowchart LR
    AP[Auth Server Pod] <--> AS[Auth Service]
    GP[Gateway Pod] <--> GS[Gateway Service]

    RMVP[Rest MVC Pod] <--> RMS[Rest MVC Service]

    AS <--> GS
    RMS <--> GS
```

## Deploy no Kubernetes

Processo padrão:

### 1. Criar YAML de deployment:

```bash
kubectl create deployment
```

### 2. Aplicar:

```bash
kubectl apply -f arquivo.yaml
```

### 3. Criar service:

```bash
kubectl create service
```

### 4. Aplicar service:

```bash
kubectl apply -f service.yaml
```