Nesta seção, será apresentado o Logbook.

O Logbook é uma biblioteca para logging de requisições e respostas HTTP. Ele é amplamente utilizado para:

* Debugging
* Auditoria

Esses são cenários comuns onde é necessário registrar o tráfego HTTP.

### Explicação Didática

Quando você consegue visualizar exatamente o que está sendo transmitido (headers e corpo da requisição/resposta), torna-se muito mais fácil identificar problemas.  

Na prática, é comum que clientes afirmem estar enviando determinados dados, mas ao analisar o tráfego real, percebe-se que a informação enviada é diferente. O Logbook permite verificar isso com precisão.  

Além disso, ele é útil para:  

* Auditoria de requisições
* Investigação de problemas
* Análise de comportamento da aplicação

### Limitações das abordagens padrão

O suporte a logging HTTP varia conforme a biblioteca utilizada:

* Algumas bibliotecas já possuem suporte embutido
* O Spring possui suporte limitado
* O Spring não consegue registrar facilmente o corpo HTTP
* Muitas soluções não permitem mascarar dados sensíveis

Isso é crítico, pois:

* Não se deve registrar senhas
* Não se deve registrar tokens de autorização
* Pode haver outros dados sensíveis que precisam ser protegidos

### Sobre o Logbook

A Zalando é uma grande varejista europeia com sede na Alemanha.

O Logbook é:

* Uma biblioteca _open source_
* Focada em logging de requisições e respostas HTTP
* Compatível com os principais servidores e clientes Java
* Uma solução padronizada para logging HTTP (incluindo o corpo)

### Principais funcionalidades

* Configurações padrão úteis (_sensible defaults_)
* Starter para Spring Boot
* Personalização de:
  * Formato de log
  * Destino
  * Condições de logging
* Suporte a mascaramento de dados sensíveis
* Integração com agregadores de logs

### Uso no projeto

Para utilizar:

* Adicionar o starter do Spring Boot
* Habilitar nível de log `trace`
* Utilizar saída em JSON (recomendado para produção)

#### Por que JSON?

Logs em JSON permitem:

* Indexação
* Busca eficiente
* Filtragem por campos específicos

Isso é extremamente útil em ambientes com logging centralizado.