Como você pode ver, **RestTemplate** é muito fácil de usar. Além disso, temos diversos recursos úteis dentro do **Spring Framework** para testá-lo, permitindo obter uma cobertura de testes adequada para nossos clientes RESTful.

Agora, nesta seção do curso, o que queremos começar a analisar é **como realizar autenticação**. Queremos **proteger nossas APIs**. Uma maneira muito simples de fazer isso é utilizando **HTTP Basic**.

Vamos utilizar **Spring Security** para habilitar **HTTP Basic authentication** em nossos **endpoints RESTful**.

No entanto, quero deixar uma observação importante. Algumas pessoas não se sentem confortáveis utilizando **HTTP Basic**. O problema é que **as credenciais de segurança — username e password — são transmitidas sem criptografia pela internet**, sendo apenas **codificadas em Base64**, o que é muito fácil de decodificar.

Por esse motivo, recomendo utilizar **HTTP Basic apenas quando o HTTPS estiver habilitado**. Assim, se o tráfego da rede estiver **criptografado**, essas credenciais estarão protegidas durante a transmissão.

Portanto, novamente, **HTTP Basic** é essencialmente uma forma **rápida e simples** de configurar segurança em um **endpoint RESTful**. Eu não o utilizaria em um **projeto corporativo (enterprise)**.

Depois desta parte, vamos analisar **OAuth 2**. Assim, após esta seção do curso sobre **Basic**, iremos configurar um **Spring Authorization Server** e, em seguida, configurar um **OAuth2 Resource Server**, que utilizará **tokens JWT**.

Veremos exatamente o que isso significa nas próximas seções do curso.

Mas primeiro, **HTTP Basic** — ele existe praticamente desde o início da Internet. Portanto, vamos dar uma olhada rápida nele e aprender como usar **Spring Security** para configurá-lo. Você verá que é **muito fácil de implementar e bastante direto**.

Isso será demonstrado nesta seção do curso antes de avançarmos para a proteção de nossas APIs utilizando **OAuth 2**, que é um pouco mais complexo — e será abordado nas próximas seções do curso.

---

**Fluxo de evolução abordado no curso:**

Testing **Spring RestTemplate** → **Spring Security - Basic** → **Spring Authorization Server** → **Spring MVC Resource Server**
