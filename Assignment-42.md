# Assignment 42: Tarefa - Adicionar Cache Eviction para Customer

**Adicionar Cache Manager para Customer**

### **Instruções da tarefa**

* Atualizar os métodos de serviço de Customer para utilizar `CacheManager` quando os dados forem alterados
* Limpar o cache nas operações de create, update, delete e patch
* Garantir tratamento null-safe ao obter o cache para limpeza
* Refatorar o `BeerService` para que o uso do `CacheManager` seja null-safe

---

## **Perguntas desta tarefa**

### [🇺🇸 English Version]

**What is a poor use case for using a cache?**

**Answer:** A poor use case for using a cache is when the underlying data changes frequently, as this leads to constant cache invalidation, reduced effectiveness, and increased overhead without significant performance benefits.

**Instructor:** A cache is not effective if the data is updated frequently.

---

### [🇧🇷 Versão em Português]

**Qual é um caso de uso inadequado para utilizar cache?**

**Resposta:** Um caso de uso inadequado para utilizar cache é quando os dados subjacentes são atualizados com frequência, pois isso resulta em invalidações constantes do cache, reduzindo sua efetividade e gerando overhead sem ganhos significativos de desempenho.

**Instrutor:** Um cache não é eficaz quando os dados são atualizados com frequência.