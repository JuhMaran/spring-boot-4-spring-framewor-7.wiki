_KBE - Introdução a Imagens em Camadas (Layered Images)_

Docker utiliza **camadas de sistema de arquivos (layers)**.

Spring Boot (a partir da versão 2.3) introduziu suporte a **layered jars**, permitindo:

- Separar dependências da aplicação
- Melhorar performance de build e deploy
- Evitar reenvio de camadas imutáveis

Estrutura:

- Camadas de dependências (maiores e estáveis)
- Camada da aplicação (menor e variável)

Benefícios:

- Deploy mais eficiente
- Redução de uso de rede
- Melhor uso de cache no Docker