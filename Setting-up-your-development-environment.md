## Configurando seu Ambiente de Desenvolvimento

Neste tópico, veremos como preparar seu ambiente para o curso.

Qualquer sistema operacional compatível com Java — **macOS**, **Windows** ou **Linux** — é adequado. Recomenda-se **8 GB de RAM** no mínimo, sendo **16 GB ou mais** o ideal.

A versão recomendada é o **Java 25 LTS**. O **Spring Framework 7** e o **Spring Boot 4** exigem **Java 17 ou superior**, portanto o Java 25 atende plenamente ao requisito. Utilizaremos **Spring Boot 4 ou superior** ao longo do curso.

Você pode usar **Oracle JDK**, **OpenJDK**, **GraalVM** ou **Temurin** — todas são ótimas opções. Para Macs com **Apple Silicon (chips M)**, recomenda-se um JDK otimizado para essa arquitetura, como o GraalVM ou uma build específica para Apple Silicon, garantindo melhor desempenho. Em todos os casos, é essencial ter o **JDK** (não apenas o JRE) instalado.

### Build e Verificação

Utilizaremos o **Apache Maven 3.9.x ou superior**, preferencialmente instalado para uso em linha de comando. Muitos projetos incluem o **Maven Wrapper**, permitindo executar o Maven sem instalação global.

Verifique seu ambiente com:

* `java -version`
* `javac -version`
* `mvn -v`

### Código-Fonte e Git

Todo o código está disponível no **GitHub** (links nos recursos das aulas). O uso do GitHub é opcional — você pode baixar os projetos em formato ZIP.

Há também um **Apêndice A** com orientações sobre Git, além de um vídeo explicando o fluxo de trabalho recomendado.

### IDE

Durante o curso, utilizo o **IntelliJ IDEA Ultimate**, mas ele não é obrigatório. Todos os exemplos são independentes de IDE.

Alunos têm acesso a um **teste gratuito de 120 dias do IntelliJ IDEA Ultimate** (veja a Seção 1). Alternativas gratuitas incluem:

* **IntelliJ IDEA Community Edition**
* **Spring Tools Suite (STS)**
* **Eclipse**
* **NetBeans**

Com isso, seu ambiente estará pronto para começarmos a trabalhar com Spring.
