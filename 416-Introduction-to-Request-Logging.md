Certo, espero que você tenha gostado do conteúdo sobre o Spring Boot Actuator. Ele é um excelente complemento ao Spring Framework e ao Spring Boot para trabalhar com aplicações em produção.

Falando em monitoramento de aplicações, uma funcionalidade muito importante é o **request logging**. Nesta seção do curso, o objetivo é apresentar uma biblioteca da Zalando que permite registrar exatamente as requisições e respostas HTTP que entram e saem da sua aplicação.

Em muitos cenários, é essencial entender com precisão o que está acontecendo no tráfego HTTP. Essa biblioteca facilita muito esse processo. Inicialmente, quando o curso foi gravado, essa biblioteca ainda não estava pronta para o Spring 6, mas agora ela já foi adaptada e funciona muito bem. Inclusive, é utilizada com frequência em ambientes de produção.

Ela oferece diversos recursos úteis, principalmente ao trabalhar com APIs RESTful, onde é comum haver divergência entre o que se imagina que está sendo enviado e o que realmente está sendo transmitido. Com essa ferramenta, é possível visualizar exatamente o que está trafegando.

Existem formas de inspecionar requisições utilizando diferentes clientes HTTP, porém isso varia bastante entre ferramentas. Essa biblioteca oferece uma abordagem unificada e consistente.

Após essa parte, o curso abordará:

* Spring Caching (muito importante para cenários com muitas leituras)
* Spring Events (um novo conceito a ser explorado)

Antes disso, será feita uma exploração do uso de request logging com a biblioteca da Zalando, permitindo visualizar requisições e respostas HTTP completas.

Spring Boot Actuator → Request Logging → Spring Caching → Spring Events