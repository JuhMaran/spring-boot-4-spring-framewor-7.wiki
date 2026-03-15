## 350. Visão Geral do Spring Cloud Gateway

Neste ponto do curso, já foram criados **três projetos distintos contendo serviços web RESTful**:

* Um utilizando **Spring MVC**
* Um utilizando **Spring WebFlux**
* Um utilizando **WebFlux.fn**

Observando as implementações realizadas anteriormente no curso, percebe-se que foram utilizadas **três versões distintas das APIs**:

* **v1** – implementada com **Spring MVC**
* **v2** – implementada com **Spring WebFlux**
* **v3** – implementada com **WebFlux.fn**

O **Spring Cloud Gateway** é uma solução utilizada para criar um **API Gateway**, cujo objetivo é **abstrair a implementação desses serviços**.

Esse padrão é muito comum em **arquiteturas de microservices**, nas quais diversos serviços independentes compõem um sistema maior. Em vez de expor diretamente cada serviço ao cliente, utiliza-se **um único ponto de entrada**, responsável por encaminhar as requisições ao serviço apropriado.

Assim, o cliente acessa apenas **um endpoint central**, enquanto o **Gateway se encarrega de rotear o tráfego para os serviços corretos**.

Outro aspecto importante é que o **Spring Cloud Gateway pode ser integrado ao Spring Security**, funcionando também como um **Resource Server**. Isso cria uma **camada adicional de segurança**, pois as requisições externas passam primeiro pelo Gateway antes de alcançar os serviços internos.

O fluxo de segurança ocorre da seguinte forma:

1. A requisição chega ao **Gateway**.
2. O **JWT Token** é recebido.
3. O Gateway executa a **validação do token**.
4. Após a validação, o tráfego é encaminhado ao serviço correspondente.

Os serviços internos também podem ser configurados como **Resource Servers**, permitindo **uma segunda validação do JWT**. Dessa forma, cria-se um **pipeline de segurança completo** ao longo de toda a comunicação.

O **Spring Cloud Gateway** é um projeto bastante útil dentro do ecossistema Spring, sendo relativamente simples de configurar. Nesta seção do curso será criado **um novo projeto dedicado ao Gateway**, que será responsável por rotear o tráfego para os serviços existentes.

A arquitetura utilizada conterá **quatro serviços por trás do Gateway**:

1. **Auth Server**
2. **REST API com Spring MVC**
3. **REST API com Spring WebFlux**
4. **REST API com WebFlux.fn**

O Gateway atuará como intermediário entre o cliente e esses serviços.

Posteriormente no curso também serão abordados processos de **build de projetos Spring Boot**, incluindo:

* Builds com **Maven**
* Builds com **Gradle**

Antes disso, esta seção será dedicada à configuração e funcionamento do **Spring Cloud Gateway**.

---

# Introdução ao Spring Cloud Gateway

O **Spring Cloud Gateway** é um **API Gateway**. Esse tipo de componente fornece **um ponto de acesso centralizado que oculta a localização real onde os serviços estão sendo executados**.

Normalmente esse padrão é aplicado em arquiteturas baseadas em **microservices**, nas quais múltiplos serviços são expostos através de:

* uma **URL base comum**
* um **caminho base (base path)**

Assim, o consumidor da API **não precisa conhecer detalhes de infraestrutura**, como portas ou servidores onde cada serviço está hospedado.

Para o cliente, o funcionamento interno torna-se **totalmente transparente**.

Ao consumir um conjunto de APIs, pode existir:

* **apenas um serviço por trás do endpoint**
* **vários serviços diferentes**

Essa complexidade é totalmente abstraída pelo **Gateway**.

---

# API Gateway como Proxy

Um **API Gateway atua como um proxy**.

Ele recebe a requisição HTTP e executa as seguintes etapas:

1. Captura os **headers** e o **body** da requisição.
2. Encaminha a requisição ao serviço apropriado.
3. Recebe a resposta gerada pelo serviço.
4. Retorna ao cliente os **headers e body da resposta**.

Fluxo simplificado:

Cliente → Gateway → Serviço → Gateway → Cliente

---

# Base Tecnológica do Spring Cloud Gateway

O **Spring Cloud Gateway**:

* Utiliza **Spring WebFlux internamente**
* Faz parte do **ecossistema Spring Cloud**

O Spring Cloud possui diversos projetos voltados à construção de sistemas distribuídos. Neste curso, porém, o foco será apenas o **Gateway**, utilizado como introdução ao conceito de **API Gateway**.

---

# Arquitetura Utilizada no Curso

Durante esta seção será configurado um ambiente composto pelos seguintes serviços:

| Serviço              | Porta |
| -------------------- | ----- |
| Spring Auth Server   | 9000  |
| Spring MVC           | 8081  |
| Spring WebFlux       | 8082  |
| Spring WebFlux.fn    | 8083  |
| Spring Cloud Gateway | 8080  |

---

# Diagrama da Arquitetura

```mermaid
flowchart LR
    Client[Client]

    Gateway[Spring Cloud Gateway - 8080]

    Auth[Spring Auth Server - 9000]

    MVC[Spring MVC Service - 8081]
    MySQL[(MySQL)]

    WebFlux[Spring WebFlux Service - 8082]
    H2[(H2 In Memory)]

    WebFluxFN[Spring WebFlux.fn Service - 8083]
    Mongo[(MongoDB)]

    Client --> Gateway

    Gateway --> Auth
    Gateway --> MVC
    Gateway --> WebFlux
    Gateway --> WebFluxFN

    MVC --> MySQL
    WebFlux --> H2
    WebFluxFN --> Mongo
```

---

# Configuração das Portas dos Serviços

Antes de prosseguir com esta seção do curso, é necessário configurar a porta de cada aplicação no arquivo:

`application.properties`

Propriedade utilizada:

```properties
server.port=1234
```

Configuração esperada para cada projeto:

| Projeto                   | Porta |
| ------------------------- | ----- |
| `spring-6-restmvc`        | 8081  |
| `spring-6-auth-server`    | 9000  |
| `spring-6-reactive`       | 8082  |
| `spring-6-reactive-mongo` | 8083  |

Também é necessário garantir que os seguintes serviços estejam em execução:

* **MySQL**
* **MongoDB**

Após configurar as portas, recomenda-se testar cada aplicação individualmente utilizando um **REST client** ou **Postman**.

Se algum desses serviços não estiver em execução, o **Spring Cloud Gateway não conseguirá realizar o roteamento corretamente**.