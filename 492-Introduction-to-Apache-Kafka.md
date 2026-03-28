Neste vídeo, vamos fazer uma introdução ao Apache Kafka. O Apache Kafka é uma plataforma distribuída de streaming de eventos (*distributed event streaming platform*). Ele possui alta taxa de transferência (*high throughput*), é tolerante a falhas (*fault tolerant*) e altamente escalável. É utilizado para construção de *pipelines* de dados em tempo real e aplicações de *streaming*, sendo muito rápido e com baixa latência nas mensagens.

Originalmente, foi desenvolvido pela LinkedIn em 2010. O projeto foi *open source* em 2011 e tornou-se um projeto de alto nível da Apache em 2012. Atualmente, o Kafka é amplamente adotado por milhares de empresas para *pipelines* de dados de alta performance.

Por exemplo, ao interagir com plataformas como redes sociais (curtir uma publicação), provavelmente há uma fila de mensagens Kafka processando esses eventos. Ele escala muito bem e possui excelente performance.

### Conceitos Fundamentais

- **Topics**: Categorias para organizar e armazenar mensagens
- **Partitions**: Divisões dos *topics* que permitem processamento paralelo
- **Producers**: Aplicações que publicam mensagens nos *topics*
- **Consumers**: Aplicações que consomem mensagens dos *topics*
- **Brokers**: Servidores que armazenam e gerenciam os *topics*
- **ZooKeeper**: Responsável por gerenciar estado e configuração do cluster (em descontinuação)
- **KRaft (Kafka Raft)**: Substituto do ZooKeeper

### Arquitetura do Kafka

```mermaid
flowchart LR
    Producer -->|Send Message| Broker1
    Producer --> Broker2
    Broker1 --> Topic1
    Broker2 --> Topic1
    Topic1 --> Consumer1
    Topic1 --> Consumer2
```

O Kafka é composto por múltiplos *brokers*, que armazenam os *topics*. A comunicação e coordenação entre eles é transparente para *producers* e *consumers*, permitindo alta escalabilidade horizontal.

### Principais Características

- **Alta taxa de transferência**: milhões de mensagens por segundo
- **Escalabilidade**: escalonamento horizontal com novos *brokers*
- **Tolerância a falhas**: replicação garante durabilidade
- **Baixa latência**: inferior a 10ms
- **Durabilidade**: persistência em disco com replicação

### Casos de Uso Comuns

- Sistemas de mensageria
- Rastreamento de atividades
- Métricas e *logging*
- *Stream processing*
- *Event sourcing*
- *Commit logs*

### Integração com Java e Spring

- Bibliotecas nativas Java
- Projeto **Spring for Apache Kafka**
- Integração simples com aplicações Spring Boot
- Suporte a modelos **imperativo** e **reativo**

### Conclusão

O Kafka é uma ferramenta essencial para construção de aplicações distribuídas modernas e *data pipelines* em tempo real. Possui forte integração com o ecossistema Java e Spring, sendo amplamente adotado em ambientes corporativos.

### Próximos Passos

- Implementar microservices
- Criar biblioteca compartilhada de mensageria (princípio DRY)
- Refatorar projeto Spring MVC
- Criar *message producer* para evento de pedido
- Testar com Kafka embarcado (*embedded Kafka*)
- Criar mensagens de pedidos de bebidas
- Implementar *order splitter* e *router*
- Criar microservices consumidores
- Agregar mensagens e publicar evento de pedido concluído