## Pre-requisites
* Database MySQL or PgSQL
* Apache2 or Nginx
* PHP 5.6 or 7.x
* Composer

## Composer installation
In your installation folder (e.g. `\var\www`), run the following **Composer** command:
```shell
composer create-project edno/kleis --no-dev
```
Setup the website in **Apache** with following commands:
```shell
cp kleis.conf /etc/apache2/sites-available/
a2dissite 000-default
a2ensite kleis
service apache2 restart
```
In a browser open the following **URL** (for default Apache configuration):
```
http://localhost/
```
Follow the **installation wizard** for completing the setup.

Once the setup is complete you can log in with the email `admin@kleis.app` and password `admin`. You should create a new super administrator and disable de default one.