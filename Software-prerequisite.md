This guide assumes you have a LAMP stack. Running the software on a FreeBSD / OpenBSD / Mac OS is possible but not guaranteed. If you are running on a WAMP stack, you will be limited to TOTP functions.(Please run it on a *nix system...Not windows....)

You will need the following software installed
* MariaDB (MySQL is OK as long as you use a relational database.)
* Apache
* php > 5
* composer
* phpMyAdmin(Optional)

**Debian**

_Stretch_
```bash
sudo apt update && sudo apt upgrade -y 

sudo apt install apache2 composer mariadb-server php7.0 

sudo systemctl start apache2 mariadb
```
**Note:** In order to login as root to database in Debian Stretch, do _sudo mysql_

_Jessie_

```bash
sudo apt update && sudo apt upgrade -y 

sudo apt install apache2 mysql-server php5 php5-cli curl

cd /usr/src && curl -sS https://getcomposer.org/installer -o composer-setup.php

php composer-setup.php --install-dir=/usr/local/bin --filename=composer

mysql_secure_installation

sudo systemctl start apache2 mysql
```
**Ubuntu**

_Xenial Xerus_
```bash
sudo apt update && sudo apt upgrade -y

sudo apt install mariadb-server apache2 composer php
```

_Trusty Tahr_

```bash
sudo apt update && sudo apt upgrade -y

sudo apt install php5 apache2 mysql-server php5-mysql php5-cli curl

mysql_secure_installation

cd /usr/local/bin

sudo curl -sS https://getcomposer.org/installer | php

sudo mv composer.phar /usr/local/bin/composer

echo "export PATH="$HOME/.composer/vendor/bin:$PATH"" >> $HOME/.profile
```

**Fedora**

_Fedora 24_

```bash
sudo dnf update 

sudo dnf install httpd mariadb-server php php-common php-mysql php-gd php-mbstring

mysql_secure_installation

sudo systemctl start httpd mariadb
```

**Gentoo**

> Finish your compile first