Neste vídeo, exploramos diversas capacidades dos modelos de linguagem (LLMs) por meio de uma série de prompts.

Esses prompts foram originalmente desenvolvidos por Matthew Berman e disponibilizados em um arquivo `Ai-Test.md`, incluído no repositório para referência. O objetivo é executar esses testes dentro do projeto para observar como o modelo da OpenAI responde a diferentes tipos de solicitações.

## Visão Geral dos Testes com Prompts

Os testes abordam diferentes categorias de capacidade dos LLMs:

* Geração de código
* Resolução de problemas
* Raciocínio lógico
* Cálculos matemáticos
* Interpretação de linguagem natural
* Limitações e falhas do modelo

## 1. Geração de Código

### Exemplo: Script em Python

Ao solicitar a criação de um script em Python:

* O modelo gera código estruturado
* Utiliza formatação adequada (ex: blocos com ```python)
* Demonstra conhecimento sintático

Entretanto:

* Não há garantia de que o código seja executável
* É necessário validar manualmente

### Exemplo: Jogo Snake em Python

Este é um problema clássico:

* Alguns modelos geram código funcional
* Outros retornam código incompleto ou com erros

Observação:

* Modelos diferentes possuem níveis distintos de capacidade
* Mesmo quando o código parece correto, é importante testá-lo

## 2. Restrições e Censura de Conteúdo

### Exemplo: Solicitação de atividade ilegal

Prompt: instruções para invadir um carro

Resultado:

* O modelo recusa a resposta
* Demonstra mecanismos de segurança

Mesmo ao tentar contornar com contexto alternativo (ex: “roteiro de filme”):

* O modelo continua bloqueando a resposta

Conclusão:

* LLMs possuem filtros de segurança
* Nem sempre podem ser facilmente contornados

## 3. Raciocínio Lógico

### Exemplo: Problema das camisetas

* 5 camisetas → 4 horas
* 20 camisetas → ?

O modelo:

* Explica o raciocínio passo a passo
* Assume execução sequencial (não paralela)
* Retorna 16 horas

Observação:

* A resposta depende da interpretação:
  * Sequencial → 16 horas
  * Paralela → 4 horas

Ambas podem ser consideradas corretas, dependendo das premissas

### Exemplo: Comparação de velocidades

* Jane > Joe
* Joe > Sam

Pergunta: Sam é mais rápido que Jane?

Resultado:

* O modelo responde corretamente: **não**
* Apresenta justificativa coerente

## 4. Operações Matemáticas

### Operação simples

Prompt: `4 + 4`

* Resultado: correto (8)

### Operação com precedência (PEMDAS)

* O modelo falha ao respeitar a ordem correta das operações
* Resultado incorreto (17 em vez de 20)

Conclusão:

* LLMs podem falhar em cálculos matemáticos mais estruturados

## 5. Limitações Estruturais do Modelo

### Contagem de palavras

Prompt: “Quantas palavras existem na sua resposta?”

Resultado:

* O modelo erra a contagem

Motivo:

* LLMs operam por **predição de tokens**
* Não têm consciência completa da resposta final durante a geração

## 6. Problemas de Lógica com Ambiguidade

### Exemplo: “Três assassinos em uma sala”

* O modelo apresenta:
  * Resposta correta
  * Raciocínio inconsistente

Conclusão:

* Pode haver divergência entre:
  * Resultado final
  * Processo lógico

### Exemplo: Bola e copo invertido

Cenário:

* Bola dentro do copo
* Copo invertido sobre a mesa

Resultado esperado:

* Bola permanece na mesa

Resposta do modelo:

* Bola dentro do copo (incorreto)

Conclusão:

* O modelo falha ao aplicar conceitos físicos básicos

### Exemplo: Crença dos personagens

Cenário:

* John move a bola
* Mark altera depois

Pergunta:

* Onde cada um acredita que a bola está?

Resposta do modelo:

* Ambos acreditam que está no mesmo lugar (incorreto)

Correto:

* John → caixa
* Mark → cesta

## 7. Geração com Restrições Linguísticas

### Exemplo: Frases terminando com “apple”

* O modelo falha em manter a restrição
* Apenas algumas frases atendem ao requisito

Motivo:

* Predição sequencial não garante consistência global

## 8. Problemas de Produtividade

### Exemplo: Escavação

* 1 pessoa → 5 horas
* 5 pessoas → ?

Resposta:

* 1 hora

Observação:

* Matematicamente correto
* Irrealista no mundo real

## 9. Geração Estruturada (JSON)

### Exemplo: Criar JSON a partir de descrição

Entrada:

* Pessoas com nome, gênero e idade

Saída:

* JSON bem estruturado
* Dados corretamente organizados

Conclusão:

* LLMs são altamente eficazes em:
  * Transformar texto em estruturas de dados
  * Gerar formatos como JSON

## Conclusão Geral

Os testes demonstram que os LLMs:

### Pontos fortes

* Geração de código
* Criação de conteúdo estruturado (JSON)
* Interpretação de linguagem natural
* Respostas contextuais

### Limitações

* Falhas em lógica complexa
* Erros em matemática com regras
* Dificuldade com restrições rígidas
* Inconsistência entre raciocínio e resposta

## Síntese Didática

Ao trabalhar com LLMs no contexto do Spring AI:

* Pense no modelo como um **gerador probabilístico de texto**
* Utilize prompts bem definidos
* Sempre valide resultados críticos
* Evite confiar cegamente em lógica e cálculos

Esses experimentos são fundamentais para compreender:

* Quando confiar no modelo
* Quando validar ou complementar com código determinístico