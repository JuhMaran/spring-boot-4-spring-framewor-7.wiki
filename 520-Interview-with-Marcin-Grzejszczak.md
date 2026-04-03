_Entrevista com Marcin Grzejszczak - Líder do Spring Cloud Contract_

John Thompson (Instrutor): Sou um grande fã do Spring Cloud Contract. É algo que utilizo no meu trabalho profissional e inclusive tenho uma contribuição open source para o projeto, permitindo definir contratos usando OpenAPI.

Neste vídeo, vou conversar com Marcin, fundador do Spring Cloud Contract. Vamos falar não apenas sobre Spring Cloud Contract, contratos orientados ao consumidor (*consumer driven contracts*), por que utilizá-los, e também sobre seu novo curso abordando o tema.

---

John Thompson (Instrutor): Estamos aqui com Marcin — e não vou tentar pronunciar seu sobrenome. Ele criou um novo curso chamado *Hands on Guide to Spring Cloud Contract*, focado na criação de contratos orientados ao consumidor para testes de contrato.

Muitas pessoas ainda não entendem bem esse conceito. Você pode explicar, de forma resumida, o que é um *consumer driven contract*?

Marcin Grzejszczak: Em resumo, contratos orientados ao consumidor são um processo em que os consumidores direcionam a criação e evolução da API.

Isso faz sentido porque são os consumidores que utilizam a API, então sabem como ela deve funcionar. Os produtores normalmente não consomem sua própria API.

Esse modelo muda a abordagem tradicional, permitindo que os consumidores definam a API. Além disso, garante que os testes de integração façam sentido, pois os próprios consumidores criam os *stubs* dos serviços.

Sem isso, os *stubs* ficam rapidamente desatualizados ou até inconsistentes com a realidade. Com *contract testing*, garantimos validade e reutilização dos *stubs* e que a API seja realmente utilizável.

---

John: Isso faz muito sentido. No meu trabalho, lidando com APIs públicas, surgiu a dúvida: quem define a API?

Sem consumidores direcionando, um desenvolvedor pode alterar comportamento, adicionar campos ou mudar requisitos sem controle. Isso gera inconsistência entre código, testes e documentação. Qual é a fonte de verdade da API?

Marcin: Nesse caso, você está aplicando uma abordagem orientada ao produtor. Com muitos consumidores, é impossível gerenciar todos os requisitos individualmente.

Então você define:

- Esta é a API
- Este é o modo de uso
- Estes são cenários de uso

Vai além de um simples schema — inclui cenários reais. Em APIs públicas, essa abordagem é praticamente obrigatória.

---

John: E como garantir que mudanças não quebrem consumidores?

Marcin: Tivemos um caso onde um desenvolvedor corrigiu um typo na API. No servidor ficou correto, mas os consumidores não foram informados — tudo quebrou.

Com Spring Cloud Contract, isso seria evitado. O contrato impediria mudanças incompatíveis. A correção teria que ser feita de forma *non-breaking*, por exemplo, mantendo duas versões temporariamente.

---

John: Pode falar um pouco da história do Spring Cloud Contract?

Marcin: Surgiu durante a migração de monólito para microserviços.

Cada equipe criava seus próprios *stubs* do monólito (usando WireMock), mas ninguém compartilhava. Quando o monólito mudava, os *stubs* ficavam desatualizados.

Criamos então uma solução chamada Accurest.

A principal diferença para outras ferramentas era que:

- Elas seguiam abordagem orientada ao consumidor
- Nós queríamos responsabilidade no produtor

Consumidores podem sugerir mudanças (via pull request), mas não impor.

Posteriormente, o projeto foi incorporado ao Spring Cloud e passou a se chamar Spring Cloud Contract.

---

John: A ferramenta pode parecer complexa no início.

Marcin: Sim, há muitas partes envolvidas. O principal é entender o fluxo entre consumidor e produtor.

Recomendações:

- Manter contratos simples
- Evitar transformar testes end-to-end em contract tests
- Evitar contratos complexos difíceis de manter

Também reconhecemos que a documentação é extensa e precisa melhorar. Estamos trabalhando para torná-la mais orientada ao uso.

---

John: Na prática, há sobreposição entre tipos de testes.

Marcin: Sim, e valorizamos feedback da comunidade para melhorar isso.

---

John: A ferramenta gera testes automaticamente, o que pode confundir.

Marcin: Exato. Ela implementa um processo completo, não apenas uma ferramenta isolada. É necessário entender o processo.

John: Em ambientes regulados, como financeiro, isso ajuda?

Marcin: Sim. O fluxo com pull requests garante auditoria e controle de mudanças desde o início.

---

John: Desenvolvedores precisam conhecer testes para usar a ferramenta.

Marcin: Sim, embora não seja obrigatório usar Spring. Pode ser usado com JVM (JUnit) ou até fora da JVM (Docker).

### Sobre o curso

Marcin: O curso aborda:

- Fundamentos de testes (unitários, integração, end-to-end)
- Automação de testes
- Conceito de contract testing
- Uso do Spring Cloud Contract

Inclui:

- DSLs
- Configuração
- Plugins
- Base classes

Há um módulo completo mostrando o fluxo do início ao fim (consumer e producer), incluindo:

- Artifactory
- Jenkins
- GitLab

Também demonstra:

- Extensão do framework
- Criação de DSL customizada
- Testes em aplicações JVM e não-JVM