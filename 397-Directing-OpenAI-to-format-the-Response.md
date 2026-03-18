Nesta aula, exploramos como controlar o formato da resposta do modelo.

Foi criado um novo endpoint:

* `/capitalWithInfo`

Ele retorna mais informações além da capital, como:

* População
* Região
* Idioma
* Moeda

### Template com formatação direcionada

Utilizamos um template com instruções explícitas:

````st
Respond with the following format:
The capital of ```stateOrCountry``` is ```capital```.
...
````

Os delimitadores com ` ``` ` ajudam o modelo a identificar os campos a serem preenchidos.

### Resultado

O modelo passa a retornar respostas estruturadas e previsíveis, seguindo o formato solicitado.

### Observação importante

Modelos de linguagem podem:

* Inventar informações (alucinação)
* Gerar dados imprecisos

Por isso, é importante validar dados críticos.