Documentação do portal Mconf-Web da UFRGS.

O código da aplicação está em `https://github.com/mconf-ufrgs/mconf-web`, que é uma versão customizada do original em `https://github.com/mconf/mconf-web`.


# Configurações

Após instalar a aplicação, acessar o endereço `/login` da mesma (e.g. `http://mconf-teste.ufrgs.br/login`) e logar com o usuário admin padrão:

* Username: `admin`
* Senha: `admin`

Após entrar com a conta `admin`, a senha deste usuário pode ser modificada acessando a página "account".

Acessar a página de configuração da aplicação (mais detalhes [aqui](https://github.com/mconf/mconf-web/wiki/Configuring-the-Website)) para configurar os campos abaixo. Alguns desses campos requerem que a aplicação seja reiniciada para serem aplicados. Para reiniciar a aplicação veja [esta página](https://github.com/mconf/mconf-web/wiki/Deployment#restart).

Configurações básicas:

* Application domain: `mconf.ufrgs.br`
* Language: `pt-br`
* Allow users to create new accounts: *--desmarcar--*
* Timezone: `(GMT-03:00) Brasília`
* Enable event module: *--marcar--*
* Automatically set the recording flag when creating a web conference: *--marcar--*
* Require admins to approve new registrations: *--desmarcar--*
* Enable event module: *--marcar--*
* Enable local authentication: *--desmarcar--*
* Allow users to create new accounts:  *--desmarcar--*
* Enrollments allowed to record:

    ```
Docente
Técnico-Administrativo
Funcionário de Fundações da UFRGS
Tutor de disciplina
Professor visitante
Colaborador convidado
    ```

Para a autenticação Shibboleth:

* "Shibboleth: Enable": *--marcar--*
* "Shibboleth: Environment variables":

    ```
cn
mail
ufrgsVinculo
uid
shib-.*
    ```
* "Shibboleth: Field for email": `Shib-inetOrgPerson-mail`
* "Shibboleth: Field for name": `Shib-inetOrgPerson-cn`
* "Shibboleth: Field for principal name (unique ID)": `Shib-inetOrgPerson-mail`
* "Shibboleth: Field for login": `uid`
* "Shibboleth: Always create new account": *--marcar--*
* "Shib update users": *--desmarcar--*

Com essas configurações o acesso através da federação já deve estar funcionando.

Configurações do SMTP para utilizar um **servidor de emails no localhost**:

* SMTP login: *--deixar em branco--*
* SMTP password: *--deixar em branco--*
* SMTP server: `localhost`
* SMTP domain: `localhost`
* SMTP port: `25`
* Use TLS in SMTP: *--não marcar--*
* Auto start TLS in SMTP: *--não marcar--*
* SMTP authentication type: *--deixar em branco--*
* SMTP sender: `naoresponda@ufrgs.br` (ou outro)

Como alternativa, configurações do SMTP para utilizar uma **conta do Gmail** (normalmente a maneira mais fácil de testar o envio de emails inicialmente):

* SMTP login: `ufrgs@mconf.org`
* SMTP password: *--consultar equipe--*
* SMTP server: `smtp.gmail.com`
* SMTP domain: `gmail.com`
* SMTP port: `587`
* Use TLS in SMTP: *--marcar--*
* Auto start TLS in SMTP: *--marcar--*
* SMTP authentication type: `plain`
* SMTP sender: `ufrgs@mconf.org` (ou outro)

Na aba "Web Conference", haverá um servidor de web conferência já pré-cadastrado. Modifcar as configurações deste servidor para:

* Name: `Default Server`
* URL: `http://lb2.mconf.org/bigbluebutton/api`
* Security Salt: *--consultar equipe--*
* Version: `0.9`
* String ID: `default-server`