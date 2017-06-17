## Pre-requisites
* Database MySQL or PgSQL
* Apache2 or Nginx
* PHP 5.6 or 7.x
* [Composer](https://getcomposer.org)

## Installation
### Using Composer (recommended)
At the root of the target folder (e.g. `/var/www`), run the following **Composer** command:
```shell
composer create-project edno/kleis --no-dev
```
### Using Release Package (alternative)
Download the latest [release package](https://github.com/edno/kleis/releases/) `kleis-X.Y.zip`, and extract it into the the target folder (e.g. `/var/www/kleis`):
```
unzip kleis-X.Y.zip -d /var/www/kleis
```
From the target folder, run the following **Composer** command:
```shell
composer install --no-dev
```

### Apache setup
Setup the website in **Apache** with following commands:
```shell
cp kleis.conf /etc/apache2/sites-available/
a2dissite 000-default
a2ensite kleis
service apache2 restart
```

### Finalize installation
In a browser open the following **URL** (for default Apache configuration):
```
http://localhost/
```
Follow the **installation wizard** for completing the setup.

Once the setup is complete you can log in with the email `admin@kleis.app` and password `admin`. You should create a new super administrator and disable the default one.