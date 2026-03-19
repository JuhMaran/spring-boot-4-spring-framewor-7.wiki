Uma funcionalidade relativamente recente adicionada ao Spring, em conjunto com o Java 21, é o suporte a **virtual threads**. O Spring passou a oferecer suporte a esse recurso a partir da versão 6.2.

Na configuração apresentada, temos a propriedade:

```yaml
spring:
  threads:
    virtual:
      enabled: false
      # without virtual threads - 617MB
      # with virtual threads - 454MB
```

Por padrão, as virtual threads estão desabilitadas (`enabled: false`).

## Conceito de Virtual Threads

As **virtual threads** são significativamente mais leves e eficientes em comparação com threads tradicionais (platform threads). Em Java, cada thread alocada consome uma quantidade de memória. Em aplicações como uma aplicação Spring MVC, diversas threads são utilizadas para diferentes finalidades.

É comum que discussões sobre threads foquem na execução de tarefas (*task execution*), mas o impacto vai além disso. Em uma aplicação Spring:

* Existe um pool de conexões com o banco de dados (*database pool*)
* Há múltiplos *thread pools* internos gerenciados pelo próprio Spring
* Cada um desses pools aloca threads que consomem memória

Ao utilizar virtual threads, é possível reduzir significativamente esse consumo.

## Demonstração de Consumo de Memória

Durante a execução de uma aplicação Spring MVC, foi realizada uma análise do consumo de memória do processo Java.

### Sem Virtual Threads

* Processo identificado via comando `ps -f | grep`
* Consumo de memória observado: **617 MB**

### Com Virtual Threads Ativadas

Após reiniciar a aplicação com `spring.threads.virtual.enabled: true`:

* Novo processo identificado
* Consumo de memória observado: **454 MB**

## Análise dos Resultados

A ativação de virtual threads resultou em uma economia de aproximadamente:

* **~160 MB a 200 MB por instância**

Além disso, benchmarks amplamente disponíveis demonstram que virtual threads também proporcionam:

* Maior *throughput*
* Melhor utilização de recursos

É importante destacar que muitos benchmarks focam em desempenho (throughput), mas frequentemente não consideram o impacto no consumo de memória — que, como demonstrado, é significativo.

## Impacto em Arquiteturas de Microsserviços

Esse ganho torna-se ainda mais relevante em ambientes de microsserviços, especialmente quando implantados em clusters Kubernetes.

Considere um cenário com múltiplas instâncias de uma aplicação Spring Boot:

* Cada instância economiza ~200 MB
* Em dezenas ou centenas de instâncias, isso representa uma redução expressiva no consumo total de memória
* Impacto direto no custo e na eficiência do ambiente de infraestrutura

## Requisitos

* Virtual threads foram introduzidas inicialmente como preview no Java 19
* Para uso estável, é necessário **Java 21 ou superior**
* Não são compatíveis com Java 17

## Considerações Finais

O uso de virtual threads no Spring oferece benefícios claros:

* Redução significativa no consumo de memória
* Aumento de desempenho (maior throughput)
* Configuração simples

Até o momento, não há desvantagens relevantes conhecidas no uso desse recurso.

Essa funcionalidade representa uma melhoria importante no ecossistema Java e Spring, especialmente para aplicações modernas baseadas em microsserviços e executadas em ambientes cloud.

## Nota de Atualização (Stack Atual)

Considerando o ambiente atualizado:

* Spring Framework 7
* Spring Boot 4.1.0-SNAPSHOT
* Java 25 LTS

O suporte a virtual threads está ainda mais consolidado e integrado ao ecossistema. Em versões mais recentes:

* O uso de virtual threads pode ser automaticamente otimizado por componentes internos do Spring
* Integrações com servidores embutidos (como Tomcat e Jetty) apresentam melhorias adicionais no suporte a virtual threads

Recomenda-se sempre validar:

* Compatibilidade com bibliotecas externas
* Configurações de pools que possam impactar o comportamento esperado das virtual threads