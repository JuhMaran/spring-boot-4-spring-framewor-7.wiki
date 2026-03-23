Última etapa: salvar o evento no banco.

### Passos

1. Criar `BeerAuditRepository`

2. Injetar dependências no listener:

   * `BeerMapper`
   * `BeerAuditRepository`

3. Implementar lógica no listener:

* Converter `Beer` → `BeerAudit`
* Definir tipo do evento (`BEER_CREATED`)
* Capturar usuário autenticado (se disponível)
* Persistir no banco

### Tratamento de null

O `Authentication` pode ser nulo (ex: execução fora do contexto web), então é necessário validar antes de acessar:

```java
if (event.getAuthentication() != null)
```

### Resultado

* Evento convertido e persistido corretamente
* Log de debug confirma execução

### Fluxo final completo

```mermaid
flowchart LR
    A[Controller] --> B[Service]
    B --> C[Salva Beer]
    B --> D[Publica BeerCreatedEvent]
    D --> E[Spring Context]
    E --> F[BeerCreatedListener]
    F --> G[MapStruct Mapper]
    G --> H[BeerAudit]
    H --> I[BeerAuditRepository]
    I --> J[Banco de Dados]
```

---

### Nota de Atualização

* Uso de `@UuidGenerator(style = UuidGenerator.Style.TIME)` está alinhado com **Hibernate 6**
* Substitui abordagens antigas depreciadas em versões anteriores do Spring Boot/Hibernate
* Compatível com **Spring Boot 4.x** e **Java 21+**
