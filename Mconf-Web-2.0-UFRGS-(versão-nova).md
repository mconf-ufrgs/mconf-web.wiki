## Mconf-Web UFRGS

Documentação para instalação do portal web da UFRGS.

O código da aplicação está em `https://github.com/mconf-ufrgs/mconf-web`, que é uma versão customizada do original em `https://github.com/mconf/mconf-web`.

## Instalação

Seguir o guia padrão de instalação do Mconf-Web que está [nesta página](https://github.com/mconf/mconf-web/wiki/Deployment), observando o seguinte:

* Na seção "[Download the application](https://github.com/mconf/mconf-web/wiki/Deployment#download-the-application)", substituir o comando:

    ```bash
git clone git://github.com/mconf/mconf-web.git /var/www/mconf-web/current
    ```

    Por:

    ```bash
git clone git://github.com/mconf-ufrgs/mconf-web.git /var/www/mconf-web/current
    ```

* Ainda nesta seção, no lugar de `git checkout master`, utilizar o comando: `git checkout production`.


## Instalação e configuração shibboleth

1. Habilitar SSL/HTTPS: [ver manual](https://github.com/mconf/mconf-web/wiki/SSL)
2. Habilitar o Shibboleth no servidor: [ver manual](https://github.com/mconf/mconf-web/wiki/Shibboleth)
  * Algumas configurações do Shibboleth devem ser adaptadas pra federação da UFRGS. **TODO: instruções do que deve ser adaptado.**

## Configuração inicial

Após instalar a aplicação, acessar o endereço `/login` da mesma (e.g. `http://mconf-teste.ufrgs.br/login`) e logar com o usuário admin padrão:

* Username: `admin`
* Senha: `admin`

Após entrar com a conta `admin`, a senha deste usuário pode ser modificada acessando a página "account".

Acessar a página de configuração da aplicação (mais detalhes [aqui](https://github.com/mconf/mconf-web/wiki/Configuring-the-Website)) para configurar os campos abaixo. Alguns desses campos requerem que a aplicação seja reiniciada para serem aplicados. Para reiniciar a aplicação veja [esta página](https://github.com/mconf/mconf-web/wiki/Deployment#restart).

Configurações básicas:

* Application Domain: colocar o domínio atribuído ao site.
* Language: `pt-br`
* Allow users to create new accounts: *--desmarcar--*
* Enable event module: *--marcar--*
* Timezone: `(GMT-03:00) Brasília`
* Application domain: `mconf.ufrgs.br`
* Automatically set the recording flag when creating a web conference: *--marcar--*
* Require admins to approve new registrations: *--desmarcar--*
* Enable event module: *--marcar--*
* Enable local authentication: *--marcar--*
* Allow users to create new accounts:  *--desmarcar--*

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
* "Shibboleth: Field for email": `mail`
* "Shibboleth: Field for name": `cn`
* "Shibboleth: Field for principal name (unique ID)": `mail`
* "Shibboleth: Field for login": `uid`
* "Shibboleth: Always create new account": *--marcar--*

Com essas configurações o acesso através da federação já deve estar funcionando.

Configurações do SMTP para utilizar uma **conta do Gmail** (normalmente a maneira mais fácil de testar o envio de emails inicialmente):

* SMTP login: `ufrgs@mconf.org`
* SMTP password: *--consultar equipe--*
* SMTP server: `smtp.gmail.com`
* SMTP domain: `gmail.com`
* SMTP port: `587`
* Use TLS in SMTP: *--marcar--*
* Auto start TLS in SMTP: *--marcar--*
* SMTP authentication type: `plain`
* SMTP sender: `ufrgs@mconf.org` (ou outro)

Configurações do SMTP para utilizar um **servidor de emails no localhost**:

* SMTP login: *--deixar em branco--*
* SMTP password: *--deixar em branco--*
* SMTP server: `localhost`
* SMTP domain: `localhost`
* SMTP port: `25`
* Use TLS in SMTP: *--não marcar--*
* Auto start TLS in SMTP: *--não marcar--*
* SMTP authentication type: *--deixar em branco--*
* SMTP sender: `ufrgs@mconf.org` (ou outro)

Na aba "Web Conference", haverá um servidor de web conferência já pré-cadastrado. Modifcar as configurações deste servidor para:

* Name: `Default Server`
* URL: `http://lb.mconf.org/bigbluebutton/api`
* Security Salt: *--consultar equipe--*
* Version: `0.8`
* String ID: `default-server`

## Atualização de versão

Inicie atualizando o código da aplicação

```bash
$ cd /var/www/mconf-web/current
$ git checkout production
$ git pull origin production
```

É possível que o último comando do bloco acima resulte em um erro, um conflito, caso você possua mudanças locais. Se isso acontecer, você terá que analisar as mudanças locais e resolver os conflitos manualmente. Se precisar de ajuda contate o suporte informando a saída do comando `git diff`.

Atualize as dependências:

```bash
$ bundle install --without=development test
```

Migre o banco de dados:

```bash
$ RAILS_ENV=production bundle exec rake db:migrate
```

Recompile os assets:

```bash
$ bundle exec rake RAILS_ENV=production RAILS_GROUPS=assets assets:precompile
```

Para finalizar, [reinicie o servidor](https://github.com/mconf/mconf-web/wiki/Deployment#restart).

Existem alguns arquivos de configuração (as configurações do monit, por exemplo) que não são atualizados automaticamente com os comandos acima. Para saber se algo mais precisa ser feito, consulte o changelog da aplicação na página [[Changelog]]. Para informações sobre o Mconf-Web base, changelog e road map estão [neste link](https://github.com/mconf/mconf-web/wiki/RoadMap).

