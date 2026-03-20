Adicionar e configurar o `Spring Boot Actuator` no Gateway e no Spring Auth Server:

* Projetos:
  * `spring-6-auth-server` branch `#8`
  * `spring-6-gateway` branch `#4`
* Adicionar dependência do Actuator
* Configurar segurança
* Habilitar probes do Kubernetes

## 🇺🇸 English Version

### Does Spring Boot auto-configure Spring Security for Spring Actuator?

* **Answer:** Yes, Spring Boot auto-configures Spring Security for Spring Actuator if Spring Security has not already been configured.
* **Instructor:** Yes, if you have not already configured Spring Security. If you have, Spring Boot does not configure Spring Security.

## 🇧🇷 Versão em Português

### O Spring Boot configura automaticamente o Spring Security para o Spring Actuator?

* **Resposta:** Sim, o Spring Boot configura automaticamente o Spring Security para o Spring Actuator, caso o Spring Security ainda não tenha sido configurado.
* **Instrutor:** Sim, se você ainda não tiver configurado o Spring Security. Caso já tenha, o Spring Boot não realiza essa configuração automaticamente.
