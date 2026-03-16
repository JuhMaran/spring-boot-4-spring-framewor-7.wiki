Assim como no **Spring Boot Maven Plugin**, o **Spring Boot Gradle Plugin** também permite adicionar **informações de build ao artefato gerado**.

Essas informações são extremamente úteis para:

* **Auditoria**
* **Diagnóstico**
* **Rastreamento de deploys**

## Configuração no `build.gradle`

```gradle
springBoot {
	buildInfo()
}
```

Isso instrui o plugin a gerar automaticamente **informações de build**.

---

## Arquivo Gerado

Durante o build é criado:

```
META-INF/build-info.properties
```

Exemplo:

```properties
build.artifact=spring-7-gateway-gradle
build.group=guru.springframework
build.name=spring-7-gateway-gradle
build.time=2026-03-16T17:26:37.980612100Z
build.version=0.0.1-SNAPSHOT
```

## Utilização com Spring Boot Actuator

Quando o **Spring Boot Actuator** está habilitado, essas informações podem ser expostas por meio de um endpoint:

```
/actuator/info
```

Isso permite identificar rapidamente:

* qual artefato está em execução
* quando ele foi gerado
* qual versão está implantada

## Importância no Ciclo de Deploy

Em ambientes corporativos, o ciclo típico é:

```mermaid
flowchart LR
A[Developer Build] --> B[CI Server Build]
B --> C[Artifact Repository]
C --> D[Deploy Dev]
D --> E[Deploy QA]
E --> F[Deploy Production]
```

Durante esse processo, o mesmo artefato pode ser implantado em **vários ambientes diferentes**.

O **build info** permite rastrear exatamente **qual build está sendo executado em cada ambiente**, facilitando significativamente o troubleshooting.