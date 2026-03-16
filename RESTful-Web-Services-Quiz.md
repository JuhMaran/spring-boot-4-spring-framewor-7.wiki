### What protocol did HTTP start on?

1. SSH
    
    > Veio depois e é para acesso remoto seguro
    > 
2. FTP
    
    > Protocolo de transferência de arquivos
    > 
3. telnet ✅
    
    > *HTTP started on the simple Telnet protocol*
    As primeiras versões do **HTTP (HTTP/0.9)** eram extremamente simples e, na prática, podiam ser testadas usando **Telnet**, que permitia abrir uma conexão TCP e enviar requisições HTTP manualmente.
    > 
4. AirDrop
    
    > Tecnologia da Apple, nada a ver com HTTP
    > 

### What does W3C stand for?

1. World wide Web Consortium ✅
    
    > O **W3C (World Wide Web Consortium)** é a organização responsável por definir padrões da Web, como **HTML, CSS, XML** e outras tecnologias fundamentais para a internet funcionar de forma interoperável.
    > 
2. Web Consulting
3. World Wide Web Console

### “Content-Type: text/plain” is an example of?

1. A Response Body
2. A Request Body
3. A request or response header ✅
    
    > `Content-Type: text/plain` é um **header HTTP**, usado tanto em **requisições** quanto em **respostas**, para informar o tipo de mídia (MIME type) do conteúdo que está sendo enviado no corpo da mensagem.
    > 

## Is HTTP 1.0 Encrypted?

1. Never
2. Optionally ✅
    
    > By deafult, it is not. But it can be (https)
    > 
3. Always

### Is HTTP 2 Encrypted?

1. Never
2. Optionally
3. Always ✅
    
    > Encryption is built into the HTTP 2 standard.
    > 

### Is HTTP GET Idempotent?

1. Yes ✅
2. No
    
    > Repetir um **GET** várias vezes não altera o estado do servidor — ele só **consulta** dados.
    > 

### Is HTTP POST Idempotent?

1. Yes
2. No ✅
    
    > Cada **POST** normalmente cria um novo recurso ou executa uma ação. Repetir a requisição pode gerar **efeitos diferentes** (ex: múltiplos registros).
    > 

### Is HTTP PUT Idempotent?

1. Yes  ✅
2. No
    
    > **PUT** substitui o recurso por um novo estado. Enviar o mesmo PUT várias vezes resulta no **mesmo estado final**.
    > 

### Is HTTP DELETE Idempotent?

1. Yes  ✅
2. No
    
    > Após o recurso ser deletado, novas requisições **DELETE** não mudam mais o estado do servidor (o recurso continua inexistente).
    > 

### What HTTP Method should you use to retrieve an entity?

1. GET ✅
2. FETCH
3. PULL
4. HEAD

### What HTTP Method should you use to create a new entity?

1. GET
2. PUT
3. POST ✅
    
    > *POST is used to create a new entity.*
    > 
4. PATCH

### What HTTP Method should you use to update an existing entity?

1. GET
2. PUT
3. POST
4. PATCH
5. PUT or PATCH ✅
    
    > *Both PUT and PATCH ca be used to update an existing entity.*
    >