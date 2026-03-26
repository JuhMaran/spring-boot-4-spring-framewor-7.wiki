_Atualizando Rotas do Gateway e Segurança_

Foi criado um profile `application-docker.yml`.

### Ajustes realizados

* Substituição de `localhost` por nomes dos containers:
  * `rest-mvc`
  * `reactive`
  * `auth-server`
* Inclusão de rota para o Auth Server

### Configuração de segurança

* Liberação de endpoints OAuth2 (ex: `/oauth2/token`)
* Permitir requisições sem autenticação para obtenção de token