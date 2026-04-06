_KBE - Build e Execução da Imagem Docker_

### Build da Imagem

Pré-requisito: executar `mvn package` para gerar o `.jar`.

```bash
docker build -f src/main/dockerBase/Dockerfile -t kbe-rest .
```

### Execução

```bash
docker run -p 8080:8080 kbe-rest
```

### Observações

- A aplicação será exposta na porta **8080**
- Logs do Spring Boot serão exibidos no terminal
- Pode-se testar via Postman ou curl

Para interromper:

```bash
Ctrl + C
```