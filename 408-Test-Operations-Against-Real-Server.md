Nesta aula, validamos a implementação contra um ambiente real.

### Arquitetura utilizada

Fluxo das requisições:

```mermaid
flowchart TD
    A["spring-7-restclient (8888)"]
    B["spring-7-gateway (8080)"]
    C["spring-7-auth-server (9000)"]
    D["spring-7-rest-mvc (8081)"]

    A --> B
    B --> C
    B --> D
```

### Componentes necessários

* `Spring Cloud Gateway` (porta 8080)
* `Spring Authorization Server` (porta 9000)
* `Spring REST MVC` (porta 8081)
* Banco de dados MySQL ativo

### Execução

* O `RestClient` envia requisições para o Gateway
* O Gateway roteia para o serviço REST
* A autenticação é feita via OAuth2 (JWT)

### Resultado

* As requisições são corretamente roteadas
* O servidor REST recebe as chamadas
* Os testes executam contra o servidor real
* Algumas diferenças de contagem podem ocorrer (não críticas)

### Conclusão

* O `RestClient` é uma alternativa moderna ao `RestTemplate`
* Internamente ainda utiliza a mesma infraestrutura
* Oferece uma API fluente mais moderna e agradável
* Suporta todas as operações REST comuns:
  * `GET`
  * `POST`
  * `PUT`
  * `DELETE`

### Observação sobre versões

* O `RestClient` foi introduzido nas versões mais recentes do Spring (Spring Boot 3.2+)
* No ambiente atual (`Spring Boot 4.x`), ele está estável e recomendado para uso
* O `RestTemplate` permanece funcional, porém é considerado legado para novos desenvolvimentos
