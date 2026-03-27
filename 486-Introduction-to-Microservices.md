Neste vídeo, vamos abordar uma introdução a microservices. Microservices são serviços pequenos e focados. Cada serviço deve possuir seu próprio repositório. Eles são isolados de outros serviços e não devem ser empacotados junto com outros serviços no momento do deploy.

É importante que sejam **fracamente acoplados (loosely coupled)**. A interação entre serviços deve ocorrer de forma **agnóstica em relação à tecnologia**. Por exemplo, serviços RESTful utilizam HTTP e JSON, o que promove desacoplamento. Da mesma forma, o uso de mensageria com payloads em JSON permite interoperabilidade.

Isso significa que não importa se um serviço está implementado em Java e outro em Python — utilizando JSON como meio de troca, qualquer linguagem pode interagir. É comum, portanto, misturar diferentes linguagens em uma arquitetura maior.

Na arquitetura de microservices:

* As aplicações são compostas por múltiplos microservices
* Cada serviço possui seu próprio banco de dados (quando necessário)
* Cada microservice é implantado de forma independente
* É possível escalar serviços individualmente
* CI/CD torna-se mais simples devido à menor complexidade dos serviços

Isso difere significativamente de aplicações monolíticas, que possuem forte acoplamento e dependências complexas.

### Benefícios dos Microservices

* **Facilidade de entendimento e desenvolvimento:** serviços menores e mais focados
* **Qualidade de software:** escopo reduzido melhora a qualidade
* **Escalabilidade:** serviços podem ser escalados individualmente
* **Confiabilidade:** falhas são isoladas
* **Flexibilidade tecnológica:** qualquer linguagem ou stack pode ser utilizada

### Desvantagens dos Microservices

* Testes de integração mais complexos
* Deploy mais complexo (múltiplos serviços)
* Maior custo operacional
* Necessidade de múltiplos repositórios, bancos e pipelines
* Maior consumo de recursos de hardware
* Tratamento de erros mais complexo

### Qual o tamanho ideal de um Microservice?

Essa é uma discussão recorrente:

* Pode ser tão pequeno quanto um único endpoint
* Pode conter dezenas de endpoints
* Não há resposta única — depende do contexto

Uma diretriz comum é o conceito da **Two Pizza Team (Amazon)**:

* Um microservice deve ser mantido por uma equipe pequena (~12 pessoas)

Além disso:

* Quanto maior a necessidade de escalabilidade, mais especializado o serviço deve ser
