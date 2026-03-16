Um **Spring Boot Executable Jar** é um artefato autocontido que pode ser executado diretamente pela JVM.

Após extrair o jar, é possível observar a estrutura interna:

```
BOOT-INF/
META-INF/
```

### Estrutura

```
BOOT-INF
 ├── classes
 └── lib
```

| Diretório | Conteúdo                      |
| --------- | ----------------------------- |
| `classes` | Código compilado da aplicação |
| `lib`     | Todas as dependências         |

---

## Arquivo Manifest

Dentro de:

```
META-INF/MANIFEST.MF
```

é definido o **entry point da aplicação**.

Exemplo conceitual:

```
Main-Class: org.springframework.boot.loader.launch.JarLauncher
Start-Class: SpringRestMvcApplication
```

Fluxo de execução:

```mermaid
flowchart TD
A[java -jar application.jar] --> B[Spring Boot JarLauncher]
B --> C[Start-Class]
C --> D[Main Application Class]
D --> E[Spring Boot Application Startup]
```
