### Objetivo

Dividir pedidos e rotear mensagens por tipo.

### Novos Eventos

- `DrinkRequest`
- `DrinkPreparedEvent`

### Topics Criados

- `drink.request.icecold`
- `drink.request.cold`
- `drink.request.cool`

### Lógica

```mermaid
flowchart TD
    Order --> Splitter
    Splitter --> IceCold
    Splitter --> Cold
    Splitter --> Cool
```

- Divide pedidos em itens individuais
- Roteia conforme estilo da bebida