## Add Logbok to Spring RestClient

### Assignment instructions

- Add Logbook and JSON logging to the RestClient
- WebClient project - ‘spring-6-restclient’ branch #5
- Add Logbook Dependencies and Configuration

### Questions for this assignment

[**🇺🇸 English Version]**

Why do we use JSON for Log Output?

**Answer:** JSON is used for log output because it provides a structured and standardized format, making logs easier to parse, index, and analyze by log aggregation systems such as ELK stack or centralized logging platforms.

**Instructor:** Logs are commonly exported to log aggregators, JSON helps for indexing and searching

[🇧🇷 Versão em Português]

Por que utilizamos JSON para a saída de logs?

**Resposta:** Utilizamos JSON para a saída de logs porque ele fornece um formato estruturado e padronizado, facilitando o parsing, a indexação e a análise por sistemas de agregação de logs, como a stack ELK ou plataformas centralizadas de logging.

**Instrutor:** Os logs são comumente exportados para agregadores de logs, e o JSON facilita a indexação e a busca.

---

## Observações Técnicas (boas práticas aplicadas)

- Uso de **JSON estruturado** → facilita observabilidade e troubleshooting
- Integração com ferramentas como **ELK (Elasticsearch, Logstash, Kibana)**
- Melhor suporte a **busca, filtros e correlação de eventos**
- Essencial para ambientes distribuídos e **microservices com Spring Boot**
