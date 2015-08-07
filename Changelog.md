## Changelog

(List of issues [here](http://dev.mconf.org/redmine/projects/mconf-web-ufrgs/issues?utf8=%E2%9C%93&set_filter=1&f%5B%5D=&c%5B%5D=tracker&c%5B%5D=status&c%5B%5D=priority&c%5B%5D=fixed_version&c%5B%5D=subject&c%5B%5D=assigned_to&c%5B%5D=updated_on&c%5B%5D=done_ratio&c%5B%5D=tags&group_by=) and [here](http://dev.mconf.org/redmine/projects/mconf-web/issues?fields[]=tags&operators[tags]=%3D&set_filter=1&values[tags][]=ufrgs). Last revision considered: [3806d89abd](https://github.com/mconf-ufrgs/mconf-web/commit/3806d89abd2cdec8541005ede5a642816f17d5a9))


**07/08/2015** _Em desenvolvimento_

* [[MWEB#1290](http://dev.mconf.org/redmine/issues/1290)] Users can now unregister from an event.
* [[MWEB#1220](http://dev.mconf.org/redmine/issues/1220)] When an anonymous user is registering for an event, now it gets the option to sign in first.
* [[MWEB#1289](http://dev.mconf.org/redmine/issues/1289)] Require email registration when an anonymous registers in an event.
* [[MWEB#1050](http://dev.mconf.org/redmine/issues/1050)] Don't create an activity in the user's timeline when updating a resource (e.g. a space) without changing any information.
* [[MWEB#1415](http://dev.mconf.org/redmine/issues/1415)] Return json responses for common errors (404, 500, 403).
* [[MWEB#1469](http://dev.mconf.org/redmine/issues/1469)] Remove unnecessary emails when a user is registered by an admin and the flag "require admin approval" is set.
* [[MWEB#1481](http://dev.mconf.org/redmine/issues/1481)] Web conference rooms of private spaces are now create as public by default.
* [[MWEB#1153](http://dev.mconf.org/redmine/issues/1153)] Allow admins to permanently remove users and spaces.
* [[MWEB#1502](http://dev.mconf.org/redmine/issues/1502)] Global admins can accept their own request to a space and choose the role.
* [[MWEB#1297](http://dev.mconf.org/redmine/issues/1297)] Use a single simple and clean layout for all emails. Also reviewed the content of several emails.
* [[MWEB#1522](http://dev.mconf.org/redmine/issues/1522)] Use complete links in all emails (e.g. "http://mconf.org/login" instead of "[login](http://mconf.org/login)").
* [[MWEB#1140](http://dev.mconf.org/redmine/issues/1140)] Fetch and store default web conference configurations. Used to make the list of conference layouts dynamic.
* [[MWEB#1511](http://dev.mconf.org/redmine/issues/1511)] Don't remove a user's posts when the user is removed.
* [[MWEB#1482](http://dev.mconf.org/redmine/issues/1482)] Improve the options to playback/download recordings with better strings, tooltips, and making links to files trigger a download of the file instead of a playback.
* [[MWEB#1530](http://dev.mconf.org/redmine/issues/1530)] Fix notifications not being sent for join requests and invitations.
* [[MWEB#1141](http://dev.mconf.org/redmine/issues/1141)] Now the configs of a web conference server are automatically fetched and saved in the db. The list of layouts will then be automatically updated to match the list in the web conference server.
* Update the default apache config to prevent the BEAST attack
* Fix recent activities for destroyed attachments
* Create a recent activity when the logo of a space is updated.
* Don't create public activities when resources are updated but nothing changed (e.g. saving a post without changing the title or description).
* Participant can now cancel registration on event via email.
* Search for more than one word separatly in user management.
* Setup mailcatcher (development only).
* Correctly highlight multiple words when searching for users in the management page.

*** Add different filters to user manage search


**19/03/2015 _(migração para a versão 2)_**

A migração para a versão 2.0 inclui inúmeras mudanças na aplicação. Entre elas estão a correção de diversos bugs, atualização de praticamente todas as bibliotecas base, melhorias no desempenho e segurança e um design mais agradável para o usuário.

A lista completa de mudanças é bastante extensa. Uma lista com as mudanças principais pode ser vista no [Changelog do Mconf-Web base](https://github.com/mconf/mconf-web/wiki/RoadMap#current-development-release-20). Além disso, os tickets que foram incluídos nessa versão podem ser vistos em http://dev.mconf.org/redmine/versions/1 e http://dev.mconf.org/redmine/versions/43.

A migração para esta versão é mais complexa que uma atualização de versão tradicional. Foi elaborado um guia específico para essa migração, que está em [[Migração para a nova versão|Migração-para-2.0-instalando-em-uma-nova-máquina]].


**01/12/2013 _(última atualização para a versão 0.8)_**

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