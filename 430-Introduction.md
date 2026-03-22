Certo, isso conclui a seção sobre **Spring Cache**. Como você pode observar, o uso de cache faz uma diferença significativa no desempenho da aplicação. Em termos gerais, o tempo necessário para ler dados da memória é cerca de mil vezes menor do que acessar o banco de dados em disco. Isso representa um impacto extremamente relevante em tempo computacional.

Quando a leitura ocorre diretamente na memória da JVM, o processo é extremamente rápido. Por outro lado, ao acessar o banco de dados, há um custo adicional: sair da JVM, trafegar pela rede, requisitar ao banco de dados, aguardar a leitura em disco e receber a resposta. Mesmo com mecanismos de cache no próprio banco, ainda existe a latência de rede, o que torna o processo significativamente mais lento.

Portanto, a leitura em memória dentro da JVM proporciona um ganho expressivo de performance.

Nesta seção do curso, iremos explorar o uso de **Spring Events**. Esse recurso existe desde as primeiras versões do Spring Framework, sendo altamente maduro e estável. Ele permite trabalhar com um modelo de **programação orientada a eventos (event-driven)**.

O foco será utilizar eventos para **auditoria (audit mapping)**. Ao realizar operações de persistência com JPA e Hibernate, podemos disparar eventos da aplicação para registrar logs de auditoria explicando por que determinada ação ocorreu.

Após esta seção:

* Haverá uma seção prática com exercícios para aplicar os conhecimentos adquiridos
* Em seguida, será abordado o uso de **Docker com Spring Boot**

Fluxo do curso:

```
Spring Cache → Spring Events → Aplicação prática → Docker com Spring Boot
```