### Componentes

- MySQL
- Kafka
- Zookeeper
- Microservices
- Gateway

### Health Check

Garante que o banco esteja pronto antes da aplicação iniciar.

### Configuração Kafka

```yaml
spring.kafka.bootstrap-servers=kafka:9092
```

### Observação

Docker utiliza DNS interno para comunicação entre serviços.