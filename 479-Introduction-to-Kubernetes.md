### O que é Kubernetes?

Kubernetes é uma plataforma open-source para automação de deployment, escalabilidade e gerenciamento de aplicações containerizadas.

- Desenvolvido originalmente pelo Google
- Mantido atualmente pela Cloud Native Computing Foundation (CNCF)
- Nome derivado do grego: “timoneiro” ou “piloto”
- Abreviação: **K8s** (K + 8 letras + S)

### Origem e História

- Baseado no sistema interno do Google chamado **Borg**
- Open-source desde 2014
- Versão 1.0 lançada em 2015
- Tornou-se padrão de facto para orquestração de containers

### Componentes Principais

### Master Node

- **API Server**: expõe a API do Kubernetes
- **etcd**: armazenamento chave-valor do cluster
- **Controller Manager**: executa controladores
- **Scheduler**: distribui workloads entre os nodes

### Worker Nodes

- **Kubelet**: agente que garante execução dos containers
- **Kube-proxy**: proxy de rede e balanceamento
- **Container Runtime**: execução dos containers (ex.: Docker)

### Arquitetura

- **Cluster**: conjunto de máquinas (nodes)
- **Nodes**: máquinas físicas ou virtuais
- **Pods**: menor unidade de deploy
- **Services**: abstração para exposição de aplicações

### DevOps com Kubernetes

- **CI/CD**: pipelines automatizados
- **Infrastructure as Code (IaC)**: uso de YAML e Helm
- **Monitoramento**: Prometheus + Grafana
- **Logging**: ELK Stack

### Técnicas de Deploy

- `kubectl` (modo imperativo)
- Configuração declarativa com YAML
- Helm Charts (package manager)
- Operators (extensões)

### Boas Práticas

- Namespaces (dev/test/prod)
- Limites de CPU e memória
- Rolling updates (zero downtime)
- Segurança com RBAC

### Próximos Passos

- Criar cluster Kubernetes local (Docker Desktop)
- Criar deployments para as 7 imagens
- Criar services para comunicação interna