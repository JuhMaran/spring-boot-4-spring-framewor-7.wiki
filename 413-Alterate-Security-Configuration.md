Existe uma forma alternativa de configurar a segurança para o Actuator, conforme a documentação oficial.

Diferença principal:

* Uso de `securityMatcher(EndpointRequest.toAnyEndpoint())`
* Configuração direta das autorizações

### Explicação didática

O instrutor mostra que:

* Ambas as abordagens funcionam
* A segunda é a recomendada oficialmente
* A diferença está na forma como o *matcher* é aplicado na cadeia de filtros