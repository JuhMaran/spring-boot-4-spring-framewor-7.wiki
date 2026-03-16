Nesta aula iremos configurar o **build Maven** para **gerar automaticamente o arquivo da especificação OpenAPI**.

Por padrão, o Springdoc gera a especificação **em tempo de execução (runtime)**. Porém, podemos configurar o processo de build para **exportar esse documento para um arquivo dentro do projeto**.

Isso é útil para:

* versionar a especificação
* compartilhar com outros times
* gerar clientes de API
* adotar **API-first ou spec-first development**

---

### Integração entre Spring Boot Maven Plugin e Springdoc Maven Plugin

Para gerar a especificação durante o build, utilizamos dois plugins:

1. `spring-boot-maven-plugin`
2. `springdoc-openapi-maven-plugin`

O funcionamento ocorre da seguinte forma:

1. O Maven inicia a aplicação Spring Boot durante a fase de **integration-test**.
2. O plugin do Springdoc faz uma requisição para o endpoint OpenAPI.
3. A resposta é salva como arquivo no diretório `target`.

---

### Habilitando comunicação via JMX

Para que o plugin consiga se comunicar com a aplicação durante o build, precisamos habilitar o **Spring Boot Admin via JMX**.

Isso é feito adicionando o argumento JVM:

```xml
<jvmArguments>-Dspring.application.admin.enabled=true</jvmArguments>
```

Esse argumento permite que o plugin interaja com a aplicação para gerar a especificação.

---

### Configuração do plugin Springdoc

O plugin Maven do Springdoc é configurado da seguinte forma:

```xml
<plugin>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-maven-plugin</artifactId>
    <version>1.5</version>
    <configuration>
        <apiDocsUrl>http://localhost:8081/v3/api-docs.yaml</apiDocsUrl>
        <outputFileName>oa3.yml</outputFileName>
    </configuration>
    <executions>
        <execution>
            <id>integration-test</id>
            <goals>
                <goal>generate</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

Parâmetros importantes:

* `apiDocsUrl`
  Endpoint que fornece a especificação OpenAPI.

* `outputFileName`
  Nome do arquivo gerado.

---

### Executando o build

Para que a geração aconteça corretamente é necessário executar:

```
mvn verify
```

Isso ocorre porque:

* a fase **verify** executa a fase **integration-test**
* durante essa fase a aplicação é iniciada
* o plugin Springdoc gera a documentação

O arquivo gerado será salvo em:

```
target/oa3.yml
```

---

### Preferência por YAML em vez de JSON

Embora a especificação OpenAPI possa ser gerada em **JSON**, é comum preferir **YAML**.

Motivos:

* YAML é **mais legível**
* facilita **edição manual**
* reduz ruído visual em documentos grandes

Mesmo em projetos pequenos, a especificação OpenAPI pode facilmente ultrapassar **centenas de linhas**, o que torna JSON mais difícil de manter.

No exemplo desta aplicação, com apenas dois controllers e poucos endpoints, já são geradas **quase 400 linhas de YAML automaticamente**.

Isso demonstra como ferramentas como Springdoc são extremamente úteis para **acelerar a criação da documentação OpenAPI em projetos existentes**.
