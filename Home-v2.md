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

Existem alguns arquivos de configuração (as configurações do monit, por exemplo) que não são atualizados automaticamente com os comandos acima. Para saber se algo mais precisa ser feito, consulte o changelog da aplicação abaixo. Para informações sobre o Mconf-Web base, changelog e road map estão [neste link](https://github.com/mconf/mconf-web/wiki/RoadMap).


## Changelog

(List of issues [here](http://dev.mconf.org/redmine/projects/mconf-web-ufrgs/issues?utf8=%E2%9C%93&set_filter=1&f%5B%5D=&c%5B%5D=tracker&c%5B%5D=status&c%5B%5D=priority&c%5B%5D=fixed_version&c%5B%5D=subject&c%5B%5D=assigned_to&c%5B%5D=updated_on&c%5B%5D=done_ratio&c%5B%5D=tags&group_by=) and [here](http://dev.mconf.org/redmine/projects/mconf-web/issues?fields[]=tags&operators[tags]=%3D&set_filter=1&values[tags][]=ufrgs). Last revision considered: [3a0fea397d](https://github.com/mconf-ufrgs/mconf-web/commit/3a0fea397d94959c4a00e3d636ec3291972832bd))

**01/12/2013**

* Update the links to the documentation in the frontpage

**07/10/2013**

* [#984] Fix wrong message in the email sent to the admins of a space confirming that a user
accepted or rejected an invitation to join the space.
* [#1020] Fix wrong text in private messages sent for web conference invitations.
* [#973] Fix wrong full name set to users on shibboleth login.
* Remove option to invite people to spaces via email only -- now only people registered can be invited (a7d9d1f).
* Fix error when the user name passed to the application in the login via federation was not in UTF-8 (0b8b82e).

**26/08/2013**

* [#874] Add links to the documentation of "Mconf on Moodle" in the frontpage.

**15/08/2013**

* [#926] Allow more types of users to record meetings.
* [#944] Users should only be able to record in rooms they are moderators of.
* [#918] Fix wrong layout in the footer in some pages that prevented buttons from being clicked.
* [#908] Fix permission error when a user tried to update all of his recordings (in `/home/recordings`).
* [#874] Add links to the documentation in the frontpage.

**18/07/2013**

* [#756] Use the correct locale to display success message when changing languages.
* [#630] Mark private messages as read when user clicks to read them.
* [#859] Fix missing translation when the list of attachments is empty.
* [#854] Fix wrong tags in the list of attachments when seeing the page as an anonymous user.
* [#815] Redirect to the page to ask permission to join a space when trying to access a private space you're not a member of.
* [#816] All links in the list of spaces now point to the space's home (not to the page to ask to join the space).
* [#809] Block invited users from creating a conference when accessing it using the moderator password.
* [#865] The page with the list of recordings of a private space is now only available to members of the space.
* [#763] Fix wrong error messages when a private message fails to be sent.
* [#820] The role "invited" in spaces is now functional and explained in the interface.

**24/06/2013**

* [#807] Add information about Mconf-Mobile and links to download in the pages that are used to join a webcoference from a mobile device.
* [#789] New pages to join the conference when invited, to make clear the separation between user login and user access to a room (that doesn't necessarily require a login but might require an access code).
* [#814] Redirect the user to the pages he was in when logging in (works when clicking in the "login" link in the top bar).
* [#821] Translated user roles in spaces ("Admin", "Member", "Invited").
* [#837] Change the name of the room when a user changes his login (affects the welcome message shown in the webconference).

**14/06/2013**

* [#817] When a user tries to access the page to send a join request to a space he's already a member of he is redirected to the space's home page.
* [#829] Added a button to force meetings to be closed.
* [#808] When an anonymous user access a space he sees a simple button to join the conference instead of a button with a dropdown menu as shown to logged users.
* [#813] Fix errors when editing the name of a space.
* [#822] When a private space is created the webconference room is also created as private.
* [#774] Fix the tab webconference of public spaces requiring authentication for anonymous users.
* [#812] Fix unclosed \<b\> tags in the user's home page.
* [#671] Ignore blank timezones (if the user has a blank timezone will use the site's timezone).

**31/05/2013**

* [#724] Fix error when sending webconference invitations to multiple emails.
* [#775] Fix dialog box that shows the user data from the federation.
  * **Important:** Requires an update in the configurations of Apache. See [this page](https://github.com/mconf/mconf-web/wiki/Mconf-Web-Shibboleth#configuration) for instructions. [This link](https://github.com/mconf/mconf-web/blob/master/config/webserver/apache2_shibboleth.example) points to the file with the content that should be updated.
* [#770] Improve the layout of the footer in the frontpage.

**26/05/2013**

* [#770] Updated the information and layout of the footer.
* Fix wrong user information on login.

**17/05/2013**

* [#718] Rooms that belongs to disabled users or spaces cannot be accessed
* [#759] Removed text that says that the user can change his room id (he can't)
* [#766] Fix bug causing errors when trying to update a space (name, description, logo, etc)
* [#731] When a user tried to accept and invitation to join a space he was asked to create a new account, but creating new accounts is disabled in the site
* [#728] Fix huge horizontal scroll bar when uploading profile picture
* [#737] Minimum length for logins is now 1 char
* [#530] Add options to configure an external help page (when configured the website will have links pointing to http://www.ufrgs.br/cpd/servicos/redes-e-comunicacao/webconferencia-mconf)
* Updated translations

**10/05/2013**

* First version