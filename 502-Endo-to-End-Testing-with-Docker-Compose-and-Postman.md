### Ajustes Realizados

- Atualização de imagens Kafka (Confluent)
- Correção de enumerações
- Ajustes de transação (`@Transactional`)
- Uso de `saveAndFlush()`

### Problema Corrigido

Evento estava sendo enviado como *builder*, não como objeto final.

### Solução

Garantir uso de `.build()` antes de publicar.

### Resultado

- Comunicação entre microservices validada
- Kafka funcionando corretamente
- Fluxo completo testado com Postman