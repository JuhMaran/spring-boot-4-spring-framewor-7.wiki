Neste vídeo, é demonstrado como configurar a chave da API OpenAI no Spring AI.

## Configuração no `application.properties`

```properties
spring.ai.openai.api-key=${OPENAI_API_KEY}
```

## Boas práticas

* **Nunca armazenar a chave da API diretamente no código ou em arquivos de configuração**
* Utilizar **variáveis de ambiente**

A propriedade:

```properties
${OPENAI_API_KEY}
```

indica que o valor será obtido a partir de uma variável de ambiente em tempo de execução.

## Configuração no IntelliJ

Para definir variáveis de ambiente no IntelliJ:

1. Acessar:
   * Run/Debug Configurations
2. Adicionar variável de ambiente:
   * Nome: `OPENAI_API_KEY`
   * Valor: `<api-key>`
3. Configurar também nos templates:
   * Especialmente para testes (`JUnit`)

Isso garante que:

* A aplicação Spring Boot terá acesso à chave
* Os testes também conseguirão utilizar a mesma configuração

## Observação sobre testes

* Testes que dependem da API irão requerer a variável de ambiente
* Em ambientes de build (ex: Maven), isso também deverá ser configurado

## Resumo

* A chave da API é fornecida via variável de ambiente
* IntelliJ pode ser configurado para suportar execução e testes
* Segurança é mantida ao não expor credenciais no código