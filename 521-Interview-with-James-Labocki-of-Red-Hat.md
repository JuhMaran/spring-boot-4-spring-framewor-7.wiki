_Entrevista com James Labocki da Red Hat_

John Thompson (Instrutor): Hoje vou entrevistar James Labocki, engenheiro de produto da Red Hat, que trabalha com OpenShift — uma plataforma de orquestração de containers baseada em Kubernetes.

Vamos discutir Docker, seu uso em ambientes corporativos e por que empresas adotam containers.

---

John: Pode falar sobre seu papel na Red Hat?

James Labocki: Sou gerente sênior de product management na área de soluções integradas. Trabalho com tecnologias como OpenShift, OpenStack, CloudForms e Ansible.

---

John: Como está a adoção de Docker no mercado?

James: Há bastante hype, mas também adoção real.

O OpenShift é a oferta comercial da Red Hat para containers. Observamos forte adoção em setores como:

- Financeiro
- Saúde
- Outros segmentos

A adoção segue o padrão típico:

- Experimentação em desenvolvimento
- Evolução para produção

---

John: Por que rodar JVM em containers?

James: Virtualização tradicional separa hardware e sistema operacional.

Containers fazem algo similar, mas no nível da aplicação:

- Aplicações tornam-se independentes do SO
- Desenvolvedores e operações compartilham um formato comum

---

John: E segurança?

James: Containers trazem desafios:

- Propagação de vulnerabilidades
- Necessidade de *container scanning*

Ferramentas permitem:

- Análise durante build
- Monitoramento em produção

---

John: Por que containers são mais eficientes que VMs?

James: Porque utilizam recursos do kernel Linux:

- Namespaces
- Cgroups

Isso permite controle granular de CPU e memória, muito mais eficiente que VMs.

---

John: E memória na JVM?

James: Compartilhamento ocorre principalmente no nível da VM (ex: deduplicação de páginas de memória).

---

John: Sobre plugins Maven/Gradle para Docker?

James: O Fabric8 é uma das principais opções. É um projeto open source mantido pela Red Hat, com forte integração ao OpenShift.

---

### O que é OpenShift

OpenShift é uma plataforma de containers baseada em Kubernetes que oferece:

- Orquestração
- Deploy de aplicações
- Escalabilidade
- Gestão de ciclo de vida

Principais conceitos:

- Pods
- Services
- Routes

---

### Source-to-Image

Permite:

- Informar um repositório Git
- Gerar automaticamente uma imagem Docker
- Fazer deploy automático

Cada commit pode disparar novos builds automaticamente.

---

John: Isso permite CI/CD automatizado?

James: Exatamente.

---

### Ambientes disponíveis

- OpenShift Online (cloud)
- Container Development Kit (local)

---

### Automação com Ansible

Ansible permite:

- Automatizar infraestrutura
- Criar containers a partir de playbooks

---

John: Considerações finais

James: Containers e ferramentas como OpenShift e Ansible estão transformando desenvolvimento e operações.

---

John Thompson (Instrutor): Docker abre muitas possibilidades para desenvolvedores, incluindo:

- Testes de integração com containers
- Ambientes completos com:
    - RabbitMQ
    - MySQL
    - Microservices

Tudo isso pode ser orquestrado via Maven e executado em pipelines como Jenkins.

O curso demonstra como aplicar essas práticas no dia a dia de desenvolvimento Java.