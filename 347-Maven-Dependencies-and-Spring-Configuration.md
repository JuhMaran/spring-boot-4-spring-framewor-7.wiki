## 347. Dependências Maven e Configuração do Spring

Neste ponto do curso, já configuramos ambos os projetos **WebFlux** e **WebFlux.fn** como **OAuth2 Resource Servers**. O próximo passo lógico é configurar o **WebClient** para realizar autenticação, permitindo que ele consuma as APIs expostas pelos **Resource Servers**.

Portanto, nesta seção do curso, vamos realizar exatamente isso. Vamos pegar o projeto **WebClient** e adicionar **Spring Security**, configurando o projeto para utilizar nosso **Authorization Server** a fim de obter um **token JWT**. Em seguida, esse token será enviado nas requisições feitas aos **Resource Servers**.

O processo é relativamente simples, mas é um passo importante para que possamos continuar utilizando o **WebClient** para consumir os recursos disponibilizados pelos **Resource Servers**.

Nesta seção da aula, voltaremos a um projeto anterior chamado **Spring 6 WebClient**. É nele que você deve trabalhar especificamente.

A última branch utilizada nesse projeto foi a **branch número 10**, chamada **assign patch and delete**, que correspondia à conclusão de um exercício (assignment). Portanto, precisamos garantir que estamos trabalhando exatamente nessa branch antes de continuar.

No meu caso, já fiz o **checkout** dessa branch no **IntelliJ IDEA**.

Agora vou alternar para o IntelliJ.

O primeiro passo é adicionar a **dependência Maven** necessária. Para isso, vamos abrir o arquivo `pom.xml` e adicionar uma nova dependência.

Precisamos adicionar o **Spring Boot Starter** responsável pelo **OAuth2 Client**.

Essa dependência pertence ao grupo **Spring Boot**, dentro do ecossistema do **Spring Framework**.

Após adicioná-la, devemos atualizar (refresh) as dependências do Maven.

Ao incluir essa dependência, ela traz automaticamente vários componentes importantes, entre eles:

* `spring-security-config`
* `spring-security-core`
* suporte ao **OAuth2 Client**
* o projeto **JOSE**, utilizado para **parsing e manipulação de tokens JWT**

Um ponto **muito importante** é garantir que você esteja utilizando **exatamente o starter correto**.

Durante a preparação desta aula, cometi um erro ao adicionar a dependência `spring-security-oauth2-client` diretamente. Acabei gastando cerca de **duas horas tentando fazer tudo funcionar**, acreditando que estava configurando algo incorretamente.

No entanto, o problema era simplesmente a **dependência errada**.

Como consequência, a **auto-configuração do Spring Boot** não era ativada corretamente.

Por isso, certifique-se de utilizar a dependência **starter** correta:

`spring-boot-starter-security-oauth2-client`

Esse starter traz automaticamente o conjunto correto de dependências necessárias, permitindo que a **auto-configuração do Spring Boot** funcione como esperado e tornando a configuração do projeto muito mais simples.

```xml
<!-- OAuth2 Client (Security) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security-oauth2-client</artifactId>
</dependency>
```
