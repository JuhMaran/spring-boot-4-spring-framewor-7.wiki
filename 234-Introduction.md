Você pode ver como foi fácil configurar **HTTP Basic Authentication** utilizando o **Spring Security**. Essa é uma forma bastante básica de configurar segurança para suas APIs.

Novamente, lembre-se de que esse mecanismo envia as **credenciais de segurança em texto simples pela internet**, apenas **codificadas em Base64**. Como essa codificação pode ser facilmente decodificada, **esse método só deve ser utilizado quando a comunicação estiver protegida por HTTPS**. O HTTPS criptografa o tráfego que percorre a internet, impedindo que terceiros interceptem e identifiquem suas credenciais.

Portanto, essa é uma **limitação muito importante do HTTP Basic Authentication**.

Agora o que queremos fazer é começar a trabalhar com **OAuth 2**. O primeiro passo será configurar um **authentication server**.

O **Spring Authorization Server** é um projeto relativamente recente dentro do ecossistema Spring. Ele é bastante completo, possuindo diversas funcionalidades. No entanto, neste curso iremos focar especificamente em:

* OAuth 2
* obtenção de um **JWT authentication token**
* utilização desse token para autenticação em um **resource server**

Após esta seção do curso, configuraremos o **resource server** e aprenderemos como usar **RestTemplate** para obter o token e apresentá-lo em requisições.

Portanto, diversas seções do curso estão conectadas:

1. Configurar o **authorization server**
2. Configurar o **resource server**
3. Utilizar **RestTemplate** para obter e usar o token para autenticação

Existe bastante conteúdo a ser abordado. Como mencionado anteriormente, **HTTP Basic** é muito fácil de usar e configurar. Já **OAuth 2**, que é o **padrão predominante na indústria**, exige uma infraestrutura significativamente mais complexa. Por isso dedicaremos várias seções do curso a esse processo.

Nesta seção, completaremos o **primeiro passo**, que é **configurar o authorization server**.