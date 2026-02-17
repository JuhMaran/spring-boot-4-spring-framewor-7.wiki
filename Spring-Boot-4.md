# Sumário

## 1. Introdução ao Spring Boot

* Conceito
* Relação com o Spring Framework
* Objetivo de simplificação
* Problemas que resolve (configuração excessiva, XML verboso, setup complexo)

## 2. Arquitetura e Conceitos Fundamentais

### 2.1 Auto-Configuration

* Configuração automática baseada no classpath
* Redução de configuração manual

### 2.2 Starter Dependencies

* Dependências curadas
* Simplificação do gerenciamento de bibliotecas

### 2.3 Convention over Configuration

* Padrões predefinidos
* Redução de decisões repetitivas

## 3. Servidores Embarcados

* Tomcat
* Jetty
* Execução via JVM
* Porta padrão 8080
* Execução como aplicação standalone

## 4. Estrutura de Projeto Spring Boot

* Pacote controllers
* Pacote services
* Pacote repositories
* Pacote domain
* Organização em camadas

## 5. Fluxo de Requisição em uma Aplicação Spring Boot

1. Requisição HTTP via navegador
2. Tomcat embarcado
3. Controller Spring MVC
4. Camada de serviço
5. Spring Data JPA
6. Hibernate
7. Banco H2
8. Retorno via Controller
9. Geração de HTML com Thymeleaf

## 6. Configuração Externa

* application.properties / application.yml
* Profiles
* Variáveis de ambiente

## 7. Observabilidade e Produção

* Métricas
* Logging automático
* Health checks
* Diagnóstico

## 8. Evolução até o Spring Boot 4

* Melhorias na auto-configuração
* Otimizações de startup
* Melhor integração cloud-native
* Atualizações de dependências
* Evolução em observabilidade

## 9. Desenvolvimento de APIs REST

* Controllers REST
* Serialização JSON
* Integração com banco de dados
* Boas práticas

## 10. Produtividade e Mercado

* Rapidez no desenvolvimento
* Pronto para produção
* Aplicações escaláveis
* Microsserviços
* Cloud-native

## 11. Objetivos de Aprendizado

* Construção de aplicações modernas
* Desenvolvimento de APIs REST
* Uso de perfis e configurações
* Aplicação de boas práticas
* Construção de sistemas robustos e produtivos

