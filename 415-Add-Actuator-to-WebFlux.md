Nesta aula, o Actuator é adicionado a um projeto reativo (`Spring WebFlux`).

### Passos principais:

* Adicionar dependência `spring-boot-starter-actuator`
* Configurar segurança reativa (`SecurityWebFilterChain`)
* Habilitar probes do Kubernetes

### Explicação didática

O instrutor reforça:

* A configuração é muito similar ao Spring MVC
* A principal diferença está nos imports (reativo vs servlet)
* A ordem dos filtros (`@Order`) é importante:
  * Actuator primeiro (mais permissivo)
  * Segurança padrão depois (mais restritiva)
