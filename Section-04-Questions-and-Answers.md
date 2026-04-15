## Conceitos Fundamentais de REST

### 1. O que é REST e por que ele é amplamente adotado?

**Resposta Simples** 
 
REST (_Representational State Transfer_) é um estilo arquitetural para construção de APIs que utiliza HTTP para manipular recursos, geralmente representados em JSON ou XML.

**Resposta mais Elaborada** 

REST é um estilo arquitetural baseado em recursos, que utiliza HTTP para manipulação de estado via representações (geralmente JSON).

O motivo da adoção massiva não é apenas simplicidade, mas:

* **Baixo acoplamento entre sistemas**
* **Escalabilidade horizontal facilitada (stateless)**
* **Uso de infraestrutura web existente (cache, proxies, CDN)**

**Incluíndo Cenário** 

Em um sistema de e-commerce de alto tráfego:

* APIs REST permitem escalar apenas o backend (stateless)
* Load balancers distribuem requisições sem necessidade de sessão
* Cache HTTP (ex: GET /products) reduz carga no banco

### 2. REST é um padrão formal?

Não. REST não possui especificação formal como SOAP; é baseado em convenções e boas práticas amplamente adotadas pela indústria.

### 3. O que são recursos em REST?

Recursos são entidades identificadas por URIs, como `/users/1`, e representadas geralmente em JSON ou XML.

### 4. que significa Stateless em REST?

Significa que o servidor não mantém estado do cliente entre requisições; cada requisição deve conter todas as informações necessárias.

### 5. O que é HATEOAS?

É um conceito onde a API fornece links na resposta para navegação dinâmica entre recursos (auto-descoberta).

### 6. Quais são os principais verbos HTTP usados em REST?

GET, POST, PUT, PATCH e DELETE.

### 7. Como mapear HTTP para CRUD?

* GET → Read
* POST → Create
* PUT/PATCH → Update
* DELETE → Delete

## HTTP e Comunicação

### 8. Qual o papel do HTTP em APIs REST?

HTTP é o protocolo de comunicação usado para transportar requisições e respostas entre cliente e servidor.

### 9. O que compõe uma requisição HTTP?

* Method (GET, POST, etc.)
* Headers
* Body (opcional)

### 10. O que compõe uma resposta HTTP?

* Status code
* Headers
* Body (opcional)

### 11. Qual a diferença entre HTTP e HTML?

HTTP é o protocolo de transporte; HTML é o conteúdo transportado.

### 12. Quais organizações definem padrões HTTP?

IETF e W3C.

## Métodos HTTP (Verbs)

### 13. Qual a diferença entre GET e POST?

GET recupera dados; POST envia dados para criação de recursos.

### 14. Qual a diferença entre POST e PUT?

POST cria novos recursos; PUT cria ou atualiza recursos existentes.

### 15. O que faz o método PATCH?

Realiza atualização parcial de um recurso.

### 16. O que faz o método DELETE?

Remove um recurso do servidor.

### 17. O que é o método HEAD?

Semelhante ao GET, mas retorna apenas headers, sem body.

### 18. O que faz o método OPTIONS?

Retorna os métodos HTTP suportados por um endpoint.

## Safe e Idempotent

### 19. O que são métodos Safe?

Métodos que não alteram o estado do servidor (GET, HEAD, OPTIONS, TRACE).

### 20. O que é idempotência?

Propriedade onde múltiplas execuções da mesma operação produzem o mesmo resultado.

### 21. Quais métodos são idempotentes?

GET, PUT, DELETE, HEAD, OPTIONS, TRACE.

### 22. POST é idempotente?

Não. Múltiplas chamadas podem criar múltiplos recursos.

### 23. PUT é idempotente?

Sim. Repetir a operação não altera o resultado final.

## HTTP Status Codes

### 24. O que representam os códigos 2xx?

Indicam sucesso na requisição.

### 25. O que representam os códigos 4xx?

Erros do cliente (requisição inválida).

### 26. O que representam os códigos 5xx?

Erros no servidor.

### 27. Qual a diferença entre 200 e 201?

200 indica sucesso; 201 indica que um recurso foi criado.

### 28. O que significa 404?

Recurso não encontrado.

### 29. O que significa 500?

Erro interno no servidor.

## Boas Práticas REST

### 30. REST garante que APIs sejam bem implementadas?

Não. É comum ver implementações incorretas; seguir boas práticas é essencial.

### 31. Por que REST é amplamente adotado?

Devido à simplicidade, flexibilidade e uso do HTTP padrão.

### 32. Qual o formato mais comum em REST?

JSON.

## Evolução do HTTP

### 33. Quem criou o HTTP?

Tim Berners-Lee

### 34. Qual a principal diferença entre HTTP/1.1 e HTTP/2?

HTTP/2 melhora performance (latência, throughput), mas não muda a forma de desenvolver APIs REST.

### 35. O que muda no HTTP/3?

Uso do protocolo QUIC ao invés de TCP, melhorando eficiência.

### 36. Desenvolvedores precisam se preocupar com versões HTTP?

Pouco. As diferenças são principalmente de infraestrutura, não de uso de API.

## Ferramentas e Prática

### 37. Para que serve o Postman?

Ferramenta para testar APIs HTTP, visualizar headers, status e body.

### 38. O que é Content-Type?

Header que define o formato do conteúdo (ex: application/json).

### 39. O que é Accept header?

Indica ao servidor quais formatos de resposta o cliente aceita.

## Spring e REST

### 40. Qual framework Spring mais usado para REST?

Spring MVC.

### 41. O que é Spring WebFlux?

Framework reativo e não-bloqueante para construção de APIs.

### 42. Diferença entre Spring MVC e WebFlux?

MVC é blocking (Servlet API); WebFlux é non-blocking (reactive).

### 43. O que é RestTemplate?

Cliente HTTP tradicional do Spring (em manutenção).

### 44. O que é WebClient?

Cliente HTTP reativo moderno do Spring.

### 45. O que é Marshalling?

Conversão de objetos Java para JSON/XML.

### 46. O que é Unmarshalling?

Conversão de JSON/XML para objetos Java.

### 47. Qual biblioteca o Spring usa por padrão para JSON?

Jackson.

## Arquitetura e Integração

### 48. REST depende do frontend?

Não. REST desacopla completamente frontend e backend.

### 49. Por que REST facilita integração?

Porque usa padrões universais (HTTP + JSON).

### 50. Qual a relação entre REST e SPA?

SPAs consomem APIs REST para obter dados dinamicamente.

## Richardson Maturity Model

### 51. O que é RMM?

Modelo que mede a maturidade de APIs REST.

### 52. Quais são os níveis do RMM?

* Nível 0: RPC/POX
* Nível 1: Recursos
* Nível 2: Verbos HTTP
* Nível 3: Hypermedia

### 53. Qual nível é mais comum na indústria?

Nível 2.

### 54. O que caracteriza nível 3?

Uso de HATEOAS (hypermedia).

## Perguntas de Avaliação Crítica (Sênior)

### 55. Quais erros comuns em APIs REST você já viu?

Uso incorreto de verbos HTTP, ausência de idempotência, status codes inadequados e APIs não stateless.

### 56. Quando usar PUT vs PATCH?

PUT para atualização completa; PATCH para atualização parcial.

### 57. Como garantir idempotência?

Controlando a lógica do backend (ex: PUT sobrescrevendo recurso).

### 58. Por que entender HTTP é essencial?

Porque REST depende diretamente dos conceitos e mecanismos do HTTP.

### 59. REST substituiu SOAP completamente?

Não, mas REST é mais comum atualmente devido à simplicidade.

### 60. Qual o maior benefício do REST?

Desacoplamento, simplicidade e interoperabilidade.
































