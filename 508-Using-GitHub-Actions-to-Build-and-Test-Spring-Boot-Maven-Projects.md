_Utilizando GitHub Actions para Build e Testes em Projetos Spring Boot com Maven_

Neste vídeo, é demonstrado como utilizar GitHub Actions para realizar integração contínua (CI) em projetos Spring Boot com Maven.

A configuração envolve a criação do diretório `.github/workflows` e a adição de um arquivo YAML para definição do pipeline.

### Pontos principais

- Execução de builds a cada Pull Request
- Uso de `ubuntu-latest` como ambiente
- Configuração do Java 21 (Temurin)
- Uso de cache de dependências Maven
- Execução via Maven Wrapper (`./mvnw`)
- Comando: `clean verify` (compila, testa e empacota)
- Uso da flag `-no-transfer-progress` para reduzir logs

### Publicação de resultados de teste

- Utiliza action para publicar resultados no PR
- Relatórios localizados em:
    
    ```
    target/surefire-reports/TEST-*.xml
    ```

### Observações

- Cache melhora significativamente a performance dos builds
- Permissões são necessárias apenas para publicação de resultados
- Builds podem ser ignorados para mudanças irrelevantes (ex: README)