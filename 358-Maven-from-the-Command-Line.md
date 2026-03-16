## Maven a partir da Linha de Comando

A IDE executa Maven internamente, mas também é possível executar diretamente no terminal.

Quando uma tarefa é executada na IDE, na realidade ela executa um comando semelhante a:

```bash
mvn clean
```

A IDE também passa diversos parâmetros adicionais relacionados ao ambiente de execução.

---

## Maven Wrapper

Projetos Spring Boot geralmente incluem dois scripts:

```
mvnw
mvnw.cmd
```

Esses scripts são chamados de **Maven Wrapper**.

Eles permitem executar Maven **sem precisar instalá-lo na máquina**.

### Linux / Mac

```bash
./mvnw
```

### Windows

```bash
mvnw.cmd
```

---

## Executando fases do Maven

Exemplo:

```bash
mvn clean
```

Remove o diretório:

```
target/
```

---

## Executando múltiplos comandos

É possível encadear fases:

```bash
mvn clean package
```

Fluxo executado:

```
clean → validate → compile → test → package
```

Essa é uma prática muito comum em **pipelines CI/CD**.

---

## Estrutura de um Executable Jar

Após executar:

```bash
mvn clean package
```

serão gerados dois arquivos:

```
spring-7-rest-mvc-0.0.1-SNAPSHOT.jar
spring-7-rest-mvc-0.0.1-SNAPSHOT.jar.original
```

O jar executável é muito maior porque contém **todas as dependências da aplicação**.

Um arquivo `.jar` é essencialmente um **arquivo ZIP**.

Ele pode ser extraído com:

```bash
unzip spring-7-rest-mvc-0.0.1-SNAPSHOT.jar -d jar
```
