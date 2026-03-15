## 339. Dependências Maven

Como você pode observar, configurar um **Resource Server** é um processo relativamente simples e direto. O objetivo desta seção do curso é essencialmente realizar o mesmo tipo de configuração que fizemos anteriormente, porém agora aplicado ao projeto **WebFlux.fn**.

Em outras palavras, queremos configurar o projeto **WebFlux FM** para atuar também como um **Resource Server**. Para isso, precisamos seguir as etapas de configuração necessárias.

É importante destacar que a configuração é praticamente a mesma. Isso ocorre porque **WebFlux** e **WebFlux.fn** são construídos sobre o **mesmo framework subjacente**. Internamente, ambos compartilham a mesma base de código. Portanto, ao configurar um **Resource Server**, utilizaremos essencialmente os mesmos componentes e mecanismos já utilizados anteriormente.

Depois que concluirmos essa configuração, avançaremos para o estudo do **Spring Cloud Gateway**. Essa tecnologia permite **rotear requisições para diferentes serviços** dentro de uma arquitetura distribuída.

Durante o curso, iremos **simular um conjunto de microservices** utilizando três projetos que já foram construídos. Em seguida, configuraremos um **API Gateway**, permitindo que exista **um único endpoint de entrada** capaz de encaminhar requisições para os três serviços.

Porém, esse tópico será abordado mais adiante. Neste momento, nosso foco é **configurar o projeto WebFlux FM como um Resource Server**.

Fluxo conceitual desta parte do curso:

WebFlux Resource Server → WebFlux.fn Resource Server → OAuth 2.0 com `WebClient` → Spring Cloud Gateway

---

Neste vídeo estamos iniciando **uma nova seção do curso**, e para isso iremos **retornar a um projeto desenvolvido anteriormente**.

Voltaremos a trabalhar com o projeto **spring-six-reactive**, especificamente o projeto **WebFlux FM** que já foi desenvolvido em aulas anteriores.

O objetivo agora é **adicionar suporte a OAuth** nesse projeto. Portanto, certifique-se de que você está novamente trabalhando com esse projeto para acompanhar esta seção.

Mais especificamente, você deve estar utilizando **a branch 21 — “Add customer functionality”**. O projeto deve estar nesse ponto em seu ambiente caso você esteja acompanhando e codificando junto com o curso.

Agora iremos **configurar esse projeto como um OAuth Resource Server**.

O processo é o mesmo independentemente de utilizarmos:

* o modelo tradicional **MVC com programação reativa**, ou
* o modelo de **programação reativa funcional (functional reactive programming)**.

Nesta aula iremos percorrer o processo completo novamente.

Esse conteúdo foi incluído no curso porque algumas pessoas podem avançar diretamente para esta seção. Na prática, **as etapas de configuração são quase idênticas às da seção anterior**, na qual analisamos o estilo **MVC de programação reativa utilizando controllers do Spring**.

Agora faremos exatamente o mesmo processo, porém utilizando **programação funcional**.

Os demais passos continuam essencialmente os mesmos, mas nesta aula o instrutor demonstra especificamente **como atualizar este projeto para suportar OAuth Resource Server**.

---

### Adicionando a dependência Maven

O próximo passo é abrir o **IntelliJ** e adicionar a dependência Maven necessária para suportar a criação de um **OAuth Resource Server**.

Para isso, navegue até o arquivo **`pom.xml`** do projeto.

Em seguida, adicione a dependência do **Spring Security**.

Uma prática comum é adicionar **as dependências relacionadas ao Spring Security em conjunto**, facilitando a organização das dependências.

Neste caso, utilizaremos um **Spring Boot Starter** específico para OAuth.

Entre as opções disponíveis, precisamos selecionar especificamente:

`spring-boot-starter-security-oauth2-resource-server`

Observe que **não é necessário especificar a versão da dependência**. Isso acontece porque a versão já é **gerenciada pelo Parent POM do Spring Boot**, que utiliza um sistema de **dependências curadas (curated dependencies)** do Spring Framework.

Portanto, **essa é a única dependência necessária** para que o projeto passe a atuar como um **Spring OAuth Resource Server**.

Adicione essa dependência ao projeto.

No próximo vídeo, iniciaremos a **configuração do Spring Security**, responsável por transformar efetivamente o projeto em um **OAuth Resource Server**.

---

### Dependências adicionadas ao `pom.xml`

```xml

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security-oauth2-resource-server-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

---

### Nota sobre versões da stack

Com **Spring Boot 4** e **Spring Framework 7**, a dependência `spring-boot-starter-security-oauth2-resource-server` continua sendo a forma recomendada para habilitar um **OAuth 2.0 Resource Server** em aplicações reativas baseadas em **WebFlux**.

Nenhuma alteração adicional é necessária nesta etapa em relação às versões utilizadas pelo instrutor.