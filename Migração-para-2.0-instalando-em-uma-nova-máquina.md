Este guia contém as etapas para instalação do portal novo do Mconf na UFRGS utilizando uma máquina nova, onde será instalada a versão base do portal e posteriormente seraão migrados os dados da versão antiga para esta nova versão.

# Primeiro passo: Instalar o Mconf-Web 2.0

O portal Mconf-Web da UFRGS é uma versão customizada do portal Mconf-Web base que está em [mconf/mconf-web](https://github.com/mconf/mconf-web). Portanto, a instalação da nova versão é muito similar à instalação da nova versão do Mconf-Web base.

Portanto, deve-se seguir o guia padrão de instalação do Mconf-Web que está [nesta página](https://github.com/mconf/mconf-web/wiki/Deployment), observando o seguinte:

* Na seção "[Download the application](https://github.com/mconf/mconf-web/wiki/Deployment#download-the-application)", substituir o comando:

    ```bash
git clone git://github.com/mconf/mconf-web.git /var/www/mconf-web/current
    ```

    Por:

    ```bash
git clone git://github.com/mconf-ufrgs/mconf-web.git /var/www/mconf-web/current
    ```

* Ainda nesta seção, no lugar de `git checkout master`, utilizar o comando: `git checkout production`.


Concluída a instalação do portal, habilitar as funcionalidades:

1. SSL/HTTPS: [ver manual](https://github.com/mconf/mconf-web/wiki/SSL)
2. Shibboleth: [ver manual](https://github.com/mconf/mconf-web/wiki/Shibboleth)


# Segundo passo: Migrar dados e arquivos da versão antiga e verificação da migração

Existe um manual de migração feito para o Mconf-Web base que contém informações sobre essas duas etapas. Portanto, basta seguir o [step 2](https://github.com/mconf/mconf-web/wiki/Migrate-from-0.8.1-to-2.0-by-installing-a-new-server#second-step-migrate-data-and-files) e [step 3](https://github.com/mconf/mconf-web/wiki/Migrate-from-0.8.1-to-2.0-by-installing-a-new-server#third-step-cleanup) desse guia, exatamente como descritas lá.

