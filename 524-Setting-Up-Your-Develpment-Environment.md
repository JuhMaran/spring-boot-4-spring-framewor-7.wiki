_KBE - Configurando o Ambiente de Desenvolvimento_

Neste vídeo, vamos abordar os requisitos para o ambiente de desenvolvimento deste curso.

O ideal é utilizar um sistema operacional que suporte desenvolvimento Java, como:

- macOS
- Windows
- Linux

Recomenda-se:

- Pelo menos 8 GB de RAM
- Preferencialmente 16 GB para melhor desempenho

Será utilizada a versão Java 11 ou superior:

- Todo o desenvolvimento será baseado em Java 11
- Versões superiores são compatíveis
- Versões inferiores podem causar problemas

É necessário ter o **JDK instalado** (não apenas o JRE).

- Oracle JDK ou OpenJDK são adequados

Também será necessário:

- Docker Engine 20.10.0 ou superior

Para build do projeto:

- Maven 3.6.0 ou superior
- Preferencialmente instalado para uso via linha de comando

Caso necessário, consulte a documentação oficial do Apache Maven para instruções de instalação.

### Ambiente de Desenvolvimento

- Sistema operacional com suporte a Java: macOS, Windows ou Linux
- 8 GB de RAM (mínimo), 16 GB ou mais recomendado
- Java 11 ou superior
    - Oracle Java ou OpenJDK
    - JDK obrigatório
- Docker Engine 20.10.0 ou superior

### Ferramentas de Build

- Maven versão 3.6.0 ou superior
    - Preferencialmente configurado para uso via linha de comando

### Verificando o Ambiente

- Verificar Java: `java -version`
- Verificar JDK: `javac -version`
- Verificar Maven: `mvn -v`
- Verificar Docker: `docker ps`

### IDE - IntelliJ Ultimate

- IntelliJ Ultimate é utilizado no curso
- Não é obrigatório
- Os exemplos são independentes de IDE (*IDE agnostic*)
    - Maven é a ferramenta de build

Opções gratuitas de IDE incluem:

- STS
- Eclipse
- NetBeans