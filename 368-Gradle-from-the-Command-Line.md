Podemos executar o Gradle diretamente pelo terminal utilizando o **Gradle Wrapper**.

Principais comandos:

```bash
./gradlew build
```

Executa o processo completo de build.

---

### Limpar o Build

```bash
./gradlew clean
```

Remove os artefatos do diretório `build`.

---

### Executar Clean + Build

```bash
./gradlew clean build
```

Executa duas tasks em sequência:

* `clean`
* `build`

---

### Exibir Saída Detalhada

Por padrão, o Gradle é relativamente silencioso.

Para exibir todas as tasks executadas:

```bash
./gradlew --console verbose clean build
```

---

### Estrutura após o Build

Após executar o build:

```bash
cd build
cd libs
ls -ltra
```

Serão exibidos os JARs gerados.

Normalmente existem dois artefatos:

* **JAR simples**
* **JAR executável do Spring Boot**

O executável é maior, pois contém **todas as dependências empacotadas**.