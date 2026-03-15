Como você pode observar, a configuração de um **Resource Server** é bastante simples e direta. O objetivo desta seção do curso é basicamente realizar o mesmo processo que fizemos anteriormente, porém agora aplicando-o ao projeto **WebFlux.fn**.

O que queremos fazer é configurar o projeto **WebFlux.fn** para também atuar como um **OAuth2 Resource Server**. Para isso, precisamos seguir as mesmas etapas de configuração utilizadas anteriormente.

É importante lembrar que **WebFlux** e **WebFlux.fn** são construídos exatamente sobre a mesma base estrutural. Em outras palavras, por baixo dos panos, ambos utilizam a mesma infraestrutura do framework. Portanto, ao configurar um **Resource Server**, utilizaremos exatamente os mesmos mecanismos e recursos fornecidos pelo framework.

Depois que concluirmos essa configuração, mudaremos o foco para analisar o **Spring Cloud Gateway**. Esse componente é utilizado para **rotear o tráfego entre serviços** em uma arquitetura de microsserviços.

Durante o curso, iremos simular um pequeno ecossistema de microsserviços utilizando **três projetos diferentes que criamos**. Em seguida, configuraremos um **API Gateway**, permitindo que exista **um único endpoint de entrada** responsável por se comunicar com todos esses serviços. No entanto, abordaremos esse tópico mais adiante no curso.

Neste momento, nosso objetivo é pegar o projeto **WebFlux.fn** e configurá-lo como um **OAuth2 Resource Server**.

Fluxo da seção:

WebFlux Resource Server → WebFlux.fn Resource Server → OAuth 2.0 with `WebClient` → Spring Cloud Gateway

---

Neste vídeo, iniciamos uma nova seção do curso e retornamos a um projeto anterior.

Voltaremos a trabalhar com o projeto **spring-six-reactive**, que corresponde ao projeto **WebFlux.fn** desenvolvido anteriormente. Agora iremos adicionar suporte ao **OAuth2** nesse projeto.

Portanto, antes de continuar, certifique-se de retornar a esse projeto para acompanhar esta seção do curso.

Especificamente, você deve estar na **branch 21**, chamada **feature 21 Add customer**. Nesse ponto, o projeto já deve estar disponível em seu ambiente local caso esteja acompanhando o curso de forma prática.

A partir desse ponto, iremos configurar o projeto como um **OAuth2 Resource Server**.

O processo é exatamente o mesmo, independentemente de estarmos utilizando:

* Programação reativa tradicional baseada em **controllers** (estilo MVC)
* Programação reativa **funcional** utilizando **WebFlux.fn**

A razão pela qual esse conteúdo está sendo incluído novamente no curso é que alguns alunos podem começar diretamente nesta seção. Portanto, revisaremos rapidamente a configuração necessária.

Na prática, as **etapas de configuração são praticamente idênticas** às que utilizamos na seção anterior do curso, onde trabalhamos com programação reativa no estilo MVC utilizando **Spring Controllers**.

Agora faremos a mesma configuração, porém utilizando o **modelo funcional do WebFlux**.

No restante do processo, as etapas continuam sendo praticamente as mesmas. Entretanto, aqui iremos demonstrar especificamente **como atualizar este projeto existente**.

---

Agora vamos abrir o **IntelliJ** e adicionar a dependência Maven necessária para que o projeto suporte a criação de um **OAuth2 Resource Server**.

Para isso, devemos navegar até o arquivo **`pom.xml`** do projeto.

Em seguida, adicionaremos a dependência do **Spring Security** responsável pelo suporte ao **OAuth2 Resource Server**.

Normalmente, é uma boa prática **agrupar dependências relacionadas ao Spring Security**, mantendo a organização do arquivo **`pom.xml`**.

A dependência que precisamos adicionar é o **starter do Spring Boot para OAuth2 Resource Server**.

O artefato utilizado é:

`spring-boot-starter-oauth2-resource-server`

Ao procurar no repositório Maven, você verá várias dependências relacionadas ao OAuth2. Porém, a que precisamos especificamente é o **starter responsável pela configuração do Resource Server**.

Não é necessário declarar explicitamente a versão da dependência, pois ela já é gerenciada pelo **`spring-boot-starter-parent`**, que controla as versões das dependências através do mecanismo de **Dependency Management**.

Portanto, **essa é a única dependência necessária** para habilitar o projeto como um **Spring OAuth2 Resource Server**.

Certifique-se de adicionar essa dependência ao projeto.

No próximo vídeo, começaremos a trabalhar na **configuração do Spring Security**, que transformará efetivamente nosso projeto em um **OAuth2 Resource Server**.

## Nota de Atualização de Versão (Spring Boot 4 / Spring Framework 7)

Na implementação atual utilizando **Spring Boot 4**, o starter de segurança para Resource Server possui o artefato:

`spring-boot-starter-security-oauth2-resource-server`

Essa alteração reflete ajustes na organização dos starters introduzidos nas versões mais recentes do ecossistema Spring. Entretanto, funcionalmente, o objetivo permanece o mesmo: **habilitar suporte ao OAuth2 Resource Server no Spring Security**.
