Nesta seção do curso iremos estudar como **utilizar Gradle para construir um projeto Spring Boot** utilizando o **Spring Boot Gradle Plugin**.

Gradle é significativamente diferente do Maven. Embora **ambos tenham o mesmo objetivo** — automatizar o processo de build — a abordagem adotada por cada ferramenta é bastante distinta.

Já utilizei ambas extensivamente. O **Gradle é extremamente flexível**, o que pode ser uma grande vantagem quando o processo de build exige customizações complexas.

Essa flexibilidade ocorre porque:

* O **script de build é escrito em Groovy** (ou Kotlin DSL).
* Isso permite **lógica programável dentro do build**.
* O desenvolvedor pode implementar praticamente qualquer comportamento necessário.

Por outro lado, essa flexibilidade também pode tornar o sistema mais complexo de manter. Com base na experiência prática, já me deparei com situações em que precisei **resolver conflitos ou comportamentos inesperados no Gradle**.

O **Maven**, por sua vez, é extremamente estável e previsível. Ele segue uma filosofia de **convenção sobre configuração**, o que torna o processo de build mais padronizado.

Isso não significa que o Gradle seja inferior — ele é amplamente utilizado na indústria e uma excelente ferramenta. Apenas possuo uma preferência pessoal pelo Maven.

Independentemente disso, o **Spring Boot oferece excelente suporte ao Gradle**, e vamos explorar esse suporte agora.

## Estrutura e Arquivos Principais do Gradle

Gradle possui dois arquivos principais no projeto:

* `settings.gradle`
* `build.gradle`

### Arquivo `settings.gradle`

Define configurações globais do projeto, como o nome do projeto.

```gradle
rootProject.name = 'spring-7-gateway-gradle'
```

---

### Arquivo `gradle-wrapper.properties`

Define a **versão do Gradle utilizada pelo projeto**.

```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-9.3.1-bin.zip
```

Isso garante que qualquer desenvolvedor que clone o projeto utilizará **a mesma versão do Gradle**, evitando inconsistências no ambiente de build.

## Gradle Wrapper

O projeto utiliza o **Gradle Wrapper**, que permite executar Gradle **mesmo sem instalação global da ferramenta**.

Arquivos importantes:

* `gradlew` → script para **Linux / macOS**
* `gradlew.bat` → script para **Windows**

Esses arquivos funcionam de maneira semelhante ao **`mvnw`** do Maven.

## Plugins Utilizados

No arquivo `build.gradle` temos os plugins responsáveis pelo comportamento do build.

```gradle
plugins {
	id 'java'
	id 'org.springframework.boot' version '4.0.3'
	id 'io.spring.dependency-management' version '1.1.7'
}
```

### Plugin `java`

Fornece suporte para:

* Compilação Java
* Execução de testes
* Empacotamento em `jar`

---

### Plugin `org.springframework.boot`

Integra o **Spring Boot ao processo de build do Gradle**, permitindo:

* Criação de **executáveis Spring Boot**
* Integração com dependências Spring
* Execução da aplicação via Gradle

---

### Plugin `io.spring.dependency-management`

Responsável por aplicar o **gerenciamento de dependências do Spring**, permitindo importar **BOMs (Bill Of Materials)**.

## Configuração do Java

```gradle
java {
	toolchain {
		languageVersion = JavaLanguageVersion.of(25)
	}
}
```

Define o uso da **Java Toolchain**, garantindo que o build utilize **Java 25 LTS**, conforme o ambiente definido no curso.

## Repositórios

```gradle
repositories {
	mavenCentral()
}
```

As dependências do projeto serão obtidas do **Maven Central Repository**.

## Dependências do Projeto

```gradle
dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-security-oauth2-resource-server'
	implementation 'org.springframework.cloud:spring-cloud-starter-gateway-server-webflux'

	testImplementation 'org.springframework.boot:spring-boot-starter-security-oauth2-resource-server-test'
	testImplementation 'io.projectreactor:reactor-test'
	testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}
```

O projeto utiliza principalmente:

* `spring-boot-starter-security-oauth2-resource-server`
* `spring-cloud-starter-gateway-server-webflux`

Essas dependências indicam que o projeto é um **API Gateway reativo utilizando Spring Cloud Gateway**.

---

## Gerenciamento de Dependências do Spring Cloud

```gradle
ext {
	set('springCloudVersion', "2025.1.0")
}
```

```gradle
dependencyManagement {
	imports {
		mavenBom "org.springframework.cloud:spring-cloud-dependencies:${springCloudVersion}"
	}
}
```

Aqui é importado o **BOM do Spring Cloud**, garantindo compatibilidade entre as bibliotecas.

---

## Configuração de Testes

```gradle
tasks.named('test') {
	useJUnitPlatform()
}
```

Define o uso da **JUnit Platform**, utilizada por frameworks modernos de testes como:

* `JUnit 5`
* `JUnit Jupiter`

---

## Funcionamento dos Plugins no Build

Um ponto importante é entender como os plugins interagem:

* O **plugin `java`** controla o processo de build Java.
* O **plugin `org.springframework.boot`** integra-se ao processo para gerar um **executável Spring Boot**.

Essa cooperação permite que o Gradle produza um **JAR executável contendo todas as dependências**.






