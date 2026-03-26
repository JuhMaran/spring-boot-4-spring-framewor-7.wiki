Nesta seção, aprenderemos sobre o Docker Compose.

O Docker Compose é uma ferramenta para **definir e executar aplicações com múltiplos contêineres**.

### O que é Docker Compose?

* Permite definir múltiplos contêineres em um único arquivo YAML
* Um único comando pode iniciar ou parar todos os serviços
* Também pode ser utilizado para build e publicação de imagens

### Compose V1 vs Compose V2

| Característica        | Compose V1               | Compose V2            |
| --------------------- | ------------------------ | --------------------- |
| Linguagem             | Python                   | Go                    |
| Lançamento            | 2014                     | 2020                  |
| Comando               | `docker-compose`         | `docker compose`      |
| Status                | Descontinuado (jul/2023) | Ativo                 |
| Docker Desktop        | Não incluído             | Padrão desde abr/2022 |
| Propriedade `version` | Obrigatória (2.0–3.8)    | Ignorada              |
| Compatibilidade       | —                        | Compatível com V1     |

### Explicação didática

O Docker Compose resolve um problema importante: **gerenciar múltiplos contêineres de forma simples e reproduzível**.

Antes:

* Vários comandos `docker run`
* Muitos parâmetros na linha de comando
* Difícil manutenção

Agora:

* Um único arquivo YAML
* Um único comando (`docker compose up`)
* Ambiente reproduzível

### Exemplo de arquivo Docker Compose

```yaml
services:
	db:
		image: mariadb:10.6.4-focal
		command: '--default-authentication-plugin=mysql_native_password'
		volumes:
			- db_data:/var/lib/mysql
		restart: always
		environment:
			- MYSQL_ROOT_PASSWORD=somewordpress
			- MYSQL_DATABASE=wordpress
			- MYSQL_USER=wordpress
			- MYSQL_PASSWORD=wordpress
		expose:
			- 3306
			- 33060	
	wordpress:
		image: wordpress:latest
		volumes:
			- wp_data:/var/www/html
		ports:
			80:80
		restart: always
		environment:
			- WORDPRESS_DB_HOST=db
			- WORDPRESS_DB_USER=wordpress
			- WORDPRESS_DB_PASSWORD=wordpress
			- WORDPRESS_DB_NAME=wordpress			

volumes:
	db_data:
	wp_data:
```