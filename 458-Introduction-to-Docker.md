Nesta seção, vamos abordar o Docker e como utilizá-lo.

Algumas pessoas podem não estar familiarizadas com o conceito. O Docker é uma plataforma aberta para desenvolvimento, distribuição (*shipping*) e execução de aplicações. Ele permite separar a aplicação da infraestrutura, possibilitando entregas mais rápidas de software.

Com o Docker, você pode gerenciar sua infraestrutura da mesma forma que gerencia suas aplicações.

Atualmente, a maioria das aplicações é implantada utilizando Docker, seja diretamente ou por meio de sistemas de gerenciamento de containers, como Kubernetes ou OpenShift.

### O que é um Container?

Um container é um pacote leve, independente e executável de software, que inclui tudo o que é necessário para executar uma aplicação:

* Código
* Ambiente de execução (*runtime*)
* Ferramentas do sistema
* Bibliotecas
* Configurações

#### Características dos Containers

* **Isolamento:** Containers são isolados entre si.
* **Consistência:** Garantem um ambiente consistente entre desenvolvimento, testes e produção.
* **Eficiência:** Compartilham o kernel do sistema operacional do host, não exigindo um sistema operacional completo, sendo mais eficientes que máquinas virtuais.

### O que é uma Image?

Uma *image* Docker é um template somente leitura utilizado para criar containers.

* Contém a aplicação e todas as dependências necessárias para sua execução.

#### Características das Images

* **Camadas (Layers):**
  * As images são construídas em camadas.
  * Cada camada representa uma instrução no `Dockerfile`.
  * As camadas são imutáveis.
  * Alterações em uma camada não afetam as demais, tornando o build mais eficiente.
* **Portabilidade:**
  * As images podem ser compartilhadas entre diferentes ambientes e plataformas.
  * Exemplo: criar uma image no macOS e executá-la em Linux.

---

## Componentes do Docker

* **Docker Desktop** – Aplicação GUI para sistemas operacionais principais
* **Docker Engine** – Ambiente de execução dos containers
* **Docker Build** – Sistema de build para criação de images
* **Docker Compose** – Permite definir e executar aplicações multi-container
* **Docker CLI** – Interface de linha de comando do Docker
* **Docker Scout** – Ferramenta de detecção de vulnerabilidades em images
* **Docker Extensions** – Extensões de terceiros para o ambiente Docker
* **Docker Hub** – Repositório de images Docker

---

## Docker Networking

O Docker Networking permite que containers se comuniquem:

* Entre si
* Com o host Docker
* Com redes externas (ex.: internet)

### Características

* Suporte a múltiplas redes virtuais
* Containers recebem IPs virtuais
* Containers podem usar a mesma porta, pois possuem IPs distintos

---

## Docker Networking Bridge Mode

```mermaid
graph LR
    subgraph Docker Network (Bridge)
        C1[Container 1\nIP: 172.17.0.2\nPorta: 8080]
        C2[Container 2\nIP: 172.17.0.3\nPorta: 8080]
    end

    subgraph Host
        H1[Host Porta 8080 → Container 1:8080]
        H2[Host Porta 8081 → Container 2:8080]
    end

    H1 --> C1
    H2 --> C2
```

No modo *bridge*:

* Containers podem usar a mesma porta internamente.
* Para expor serviços no host, é necessário mapear portas distintas.

---

## Drivers de Rede do Docker

* **Bridge** – Driver padrão, containers isolados da rede do host
* **Host** – Sem isolamento de rede, utiliza a rede do host
* **None** – Isolamento completo
* **Overlay** – Conecta múltiplos Docker Engines em hosts diferentes
* **ipvlan** – Controle avançado de endereçamento IPv4 e IPv6
* **macvlan** – Atribui endereço MAC ao container

---

## Requisitos do Docker

Para acompanhar esta seção do curso, é necessário ter o Docker instalado.

### macOS e Windows

* Recomenda-se instalar o Docker Desktop
* Inclui:
  * Docker Engine
  * Docker Compose

### Linux

* Pode instalar:
  * Docker Desktop
    **ou**
  * Docker Engine + Docker Compose diretamente

Consulte a documentação oficial conforme sua distribuição Linux.

Na próxima seção, serão fornecidos links para instalação.