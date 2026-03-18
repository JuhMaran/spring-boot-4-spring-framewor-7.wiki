## Assignment 36: Assignment - Binding City with Info

[🇺🇸 English Version]

Bind City Info Properties to Java Record

### **Assignment instructions**

- Previously we gave OpenAI a prompt to return additional information about the capital city.
    - Population, region, language, currency
- Create a new Java Record with the additional properties. Annotate with appropriate description
- Refactor Get With Info to use new Java record, rather than the Answer record
- Update service method to use the Spring AI BeanOutputParser
- Verify JSON response is correct

### Questions for this assignment

**Why is it important to use the BeanOutputParser?**

**Answer:**
The `BeanOutputParser` is important because it provides a structured JSON schema to the OpenAI model, ensuring that the response strictly follows a predefined format. This reduces ambiguity, eliminates the need for manual JSON parsing, and allows automatic binding of the response to a Java object. Additionally, it improves reliability by enforcing constraints and metadata, guiding the model to return consistent and predictable outputs.

**Note (Update):**
In newer versions of Spring AI, `BeanOutputParser` has been deprecated and replaced by `BeanOutputConverter`, which provides the same functionality with improved API design and better compatibility with recent framework updates.

**Instructor:**
The `BeanOutputParser` provides OpenAI with a schema and metadata about the JSON structure we are providing.

---

[🇧🇷 Versão em Português]

### **Instruções da Atividade**

* Anteriormente, fornecemos ao OpenAI um prompt para retornar informações adicionais sobre a capital:
  * População, região, idioma, moeda
* Crie um novo `record` Java com essas propriedades adicionais. Anote com descrições apropriadas
* Refatore o método Get With Info para utilizar o novo `record` Java, em vez do `Answer`
* Atualize o método do serviço para utilizar o `BeanOutputParser` (atual: `BeanOutputConverter`) do Spring AI
* Verifique se a resposta JSON está correta

### **Perguntas desta atividade**

**Por que é importante utilizar o `BeanOutputParser`?**

**Resposta:**
O `BeanOutputParser` é importante porque fornece ao modelo do OpenAI um schema JSON estruturado, garantindo que a resposta siga rigorosamente um formato predefinido. Isso reduz ambiguidades, elimina a necessidade de parsing manual de JSON e permite o *binding* automático da resposta para um objeto Java. Além disso, melhora a confiabilidade ao impor restrições e metadados, orientando o modelo a retornar saídas consistentes e previsíveis.

**Nota (Atualização):**
Nas versões mais recentes do Spring AI, o `BeanOutputParser` foi descontinuado e substituído pelo `BeanOutputConverter`, que oferece a mesma funcionalidade com uma API mais moderna e melhor compatibilidade com as versões atuais do framework.

**Instrutor:**
O `BeanOutputParser` fornece ao OpenAI um schema e metadados sobre a estrutura JSON que estamos fornecendo.



