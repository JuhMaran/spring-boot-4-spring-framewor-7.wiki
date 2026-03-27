O conceito de **12 Factor App** define boas práticas para desenvolvimento e deploy de aplicações modernas, especialmente microservices.

### Princípios principais

1. **Codebase**
   * Um único repositório versionado (ex: Git/GitHub)
2. **Dependencies**
   * Dependências devem ser explicitamente declaradas (ex: Maven)
3. **Configuration**
   * Configurações devem ser externas ao artefato (não embutir credenciais)
4. **Backing Services**
   * Serviços externos (DB, APIs) devem ser tratados como recursos configuráveis
5. **Build, Release, Run**
   * Separação clara entre build, release e execução
   * Uso de artefatos imutáveis (ex: Docker)
6. **Processes**
   * Aplicações devem ser stateless
7. **Port Binding**
   * Serviços expostos via portas
8. **Concurrency**
   * Suporte a escalabilidade horizontal
9. **Disposability**
   * Inicialização rápida e desligamento seguro
10. **Dev/Prod Parity**
    * Ambientes devem ser o mais similares possível
11. **Logs**
    * Logs tratados como fluxo de eventos
12. **Admin Processes**
    * Processos administrativos devem ser isolados e reproduzíveis

Esses princípios são **agnósticos de tecnologia** e amplamente aplicáveis.