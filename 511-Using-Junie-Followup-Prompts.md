_Utilizando Prompts de Follow-up com Junie_

No vídeo anterior, o Junie foi utilizado para criar testes para o repositório `customer`. Também foi solicitado que validasse restrições, e como não existiam, o próprio Junie as adicionou.

Apesar disso, as validações não estavam alinhadas com o banco de dados. Em geral, é recomendável que as constraints da aplicação correspondam às constraints do banco.

### Uso de follow-up prompt

Foi então utilizado um follow-up prompt para corrigir isso.

Ao analisar os scripts de migração do Flyway:

- A tabela `customers` é criada
- Um script posterior adiciona o campo `email`
- Os campos `email` e `name` permitem valores nulos

A instrução fornecida ao Junie foi:

- Atualizar a entidade JPA `customer` para refletir as constraints do banco
- Atualizar o DTO correspondente com as mesmas validações

O Junie permite fornecer instruções adicionais mantendo o contexto anterior, o que possibilita refinamentos progressivos.

### Prompt de follow-up

- Atualizar constraints da entidade JPA `customer` com base nos scripts Flyway
- Atualizar o DTO correspondente com as mesmas validações

Durante a execução, o Junie:

- Analisou os scripts de migração
- Tentou aplicar as validações
- Encontrou dificuldades ao adicionar constraints de tamanho (`@Size`)
- Teve problemas com imports (`Jakarta`)
- Reverteu parcialmente alterações incorretas

### Novo follow-up prompt

Foi necessário um segundo ajuste:

- Verificar se o DTO possui as mesmas validações da entidade
- Garantir que os testes estejam passando

Após isso, o Junie:

- Compilou o projeto
- Executou testes automaticamente
- Validou que todos estavam passando

### Observações importantes

- O Junie pode:
    - Compilar o projeto
    - Executar testes
    - Validar erros de compilação
- Em alguns casos, pode:
    - Falhar ao adicionar imports corretamente
    - Necessitar múltiplos prompts para atingir o resultado esperado
- O exemplo mostrou que foram necessários **três prompts** para obter o resultado correto

### Boas práticas ao utilizar Junie

- Sempre revisar o código gerado
- Utilizar follow-ups para ajustes incrementais
- Refinar prompts para melhores resultados

### Conclusão

O fluxo de trabalho com Junie consiste em:

1. Criar um prompt inicial
2. Executar a geração automática
3. Revisar o resultado
4. Utilizar follow-up prompts para ajustes

Ferramentas de IA como o Junie são poderosas, mas exigem supervisão. A qualidade do resultado depende diretamente da qualidade dos prompts.