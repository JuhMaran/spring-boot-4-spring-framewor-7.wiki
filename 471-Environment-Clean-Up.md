### Parar containers

```bash
docker stop <container-id>
```

### Remover containers

```bash
docker rm <container-id>
```

### Verificar ambiente

```bash
docker ps
docker ps -a
```

### Objetivo

Preparar ambiente para uso de **Docker Compose**:

* Evitar conflitos de nomes
* Limpar recursos
* Padronizar execução via script

## Conclusão

Nesta seção, foram abordados:

* Criação de imagens Docker com Spring Boot
* Execução de múltiplos serviços em containers
* Comunicação entre containers via bridge network
* Configuração de Spring Security em ambiente Docker
* Integração com MySQL e MongoDB
* Uso de variáveis de ambiente para override de configuração

Esses conceitos são fundamentais para evoluir para **Docker Compose** e orquestração de serviços.
