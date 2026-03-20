Adicionar e configurar o `Spring Boot Actuator` no projeto WebFlux.fn:

* Utilizar projeto `spring-6-reactive-mongo` branch `#24`
* Adicionar dependência do Actuator
* Configurar `Spring Security`
* Habilitar probes do Kubernetes

---

## 🇺🇸 English Version

### What does the Readiness Probe do?

* **Answer:** The Readiness Probe verifies whether the application is ready to receive traffic. It determines if the service can handle incoming requests.
* **Instructor:** The Readiness Probe indicates to Kubernetes that the service is starting, but not ready for traffic.

---

## 🇧🇷 Versão em Português

### O que o Readiness Probe faz?

* **Resposta:** O Readiness Probe verifica se a aplicação está pronta para receber tráfego. Ele determina se o serviço pode processar requisições de entrada.
* **Instrutor:** O Readiness Probe indica ao Kubernetes que o serviço está iniciando, mas ainda não está pronto para receber tráfego.