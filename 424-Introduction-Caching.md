Nesta seção, abordaremos o conceito de **caching** e sua implementação com **Spring Boot**.

### Conceito de Caching

Caching é o processo de armazenar dados em um local temporário com o objetivo de melhorar o desempenho.

Esse conceito é amplamente utilizado no dia a dia:

* **Web Browsers**: armazenam recursos como imagens, CSS e JavaScript localmente para evitar downloads repetidos.
* **DNS**: armazena localmente o mapeamento entre domínio e IP para evitar consultas repetidas.
* **Databases**: mantêm dados em memória para reduzir acessos ao disco.
* **Web Servers**: utilizam cache para melhorar escalabilidade e desempenho.

---

### Prós e Contras do Caching

**Vantagens:**

* Melhor desempenho
* Maior escalabilidade

**Desvantagens:**

* Risco de dados desatualizados (*stale data*)
* Impacto depende do tipo de aplicação

---

### Quando Utilizar Caching?

**Casos ideais:**

* Operações de leitura (read-heavy)
* Dados que mudam pouco
* Redução significativa de carga no servidor e banco de dados

**Casos não recomendados:**

* Sistemas transacionais (muitas escritas)
* Dados frequentemente atualizados
* Dados modificados por sistemas externos

## I/O Performance 101

```mermaid
gantt
    title Comparação de Tempo de Acesso (I/O)
    dateFormat  X
    axisFormat %L

    section Mais Rápido
    CPU                         :done, cpu, 0, 1
    Memória Local              :done, mem, 0, 2

    section Intermediário
    Disco Local                :done, disk, 0, 4
    Rede + Memória             :done, netmem, 0, 6

    section Mais Lento
    Rede + Disco (DB Query)    :done, netdisk, 0, 10
```

### Explicação (como professor)

O desempenho de I/O (entrada/saída) é um fator crítico em aplicações:

* **CPU**: acesso mais rápido possível
* **Memória (RAM)**: extremamente rápida
* **Disco local**: mais lento que memória
* **Rede**: adiciona latência
* **Rede + Disco (ex: banco de dados)**: cenário mais lento

Mesmo que uma consulta ao banco leve apenas milissegundos, isso ainda é significativamente mais lento do que acessar dados em memória.

## Tipos de Cache

### Cache Local

* Armazenado na própria máquina (JVM)
* Utiliza memória local
* Mais rápido possível
* Não compartilhado entre instâncias

### Cache Distribuído

* Compartilhado entre múltiplos nós
* Utiliza memória distribuída
* Levemente mais lento (latência de rede)
* Muito mais escalável

## Cache Performance

```mermaid
gantt
    title Comparação de Performance de Cache
    dateFormat  X
    axisFormat %L

    section Cache
    Cache Local (Memória)         :done, local, 0, 2
    Cache Distribuído (Rede)      :done, dist, 0, 4

    section Sem Cache
    Leitura em Disco Local        :done, disk, 0, 6
    Leitura em Disco via Rede     :done, netdisk, 0, 10
```

### Explicação (como professor)

* **Cache local**: acesso direto à memória → extremamente rápido
* **Cache distribuído**: envolve rede → ainda muito rápido
* **Disco local**: mais lento
* **Rede + disco**: pior cenário

Mesmo com latência de rede, caches distribuídos continuam sendo muito mais rápidos que acessos ao banco de dados.

## Caching com Spring

O Spring Framework possui suporte robusto para caching.

### Opções disponíveis:

* **Simple Cache**
  * Baseado em `ConcurrentHashMap`
  * Cache local em memória
* **JSR-107 (Java Caching API)**
  * Implementações:
    * Ehcache
    * Hazelcast
    * Infinispan
* **Bancos de dados em memória**
  * Couchbase
  * Redis
* **No-op Cache**
  * Sem armazenamento real
  * Útil para testes

---

### Explicação (como professor)

O Spring abstrai completamente a implementação de cache. Isso significa que:

* Você pode trocar de **cache local** para **cache distribuído** sem alterar o código
* Apenas a **configuração** muda
* O código da aplicação permanece o mesmo

Nos próximos exemplos, será utilizado inicialmente o `ConcurrentHashMap`, mas os conceitos se aplicam a qualquer implementação.

---

### Nota de Atualização (Spring Boot 4 / Spring Framework 7)

* O suporte a caching permanece consistente
* APIs continuam compatíveis com JSR-107
* Redis e outras soluções distribuídas continuam sendo amplamente utilizadas
* Configurações modernas podem utilizar propriedades simplificadas via `application.yml` ou `application.properties`