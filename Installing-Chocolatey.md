Installing **Chocolatey** it's really simple.

# Installing on Linux

## Building Chocolatey

If you're a **Developer** you can build Chocolatey from it source code.

You will need install [PHP Composer](https://getcomposer.org) and in the **Chocolatey** folder run `composer install` (globally) or `php composer.phar install` (locally)

You need `php7`, `php7-mbstring`, `php7-pdo`, `php7-mysql` & `php7-json` to install Chocolatey. Most Linux distros already have it. But you can install it manually.

### Installing **php**

#### Debian/Ubuntu

<pre>
apt-get install php7.0 php7.0-common php7.0-mbstring php7.0-opcache php7.0-json php7.0-pdo php7.0-mysql
</pre>

#### ArchLinux

<pre>
pacman install php7.0 php7.0-common php7.0-mbstring php7.0-opcache php7.0-json php7.0-pdo php7.0-mysql
</pre>

#### CentOS 7

<pre>
yum install php7.0 php7.0-common php7.0-mbstring php7.0-opcache php7.0-json php7.0-pdo php7.0-mysql
</pre>

### Installing **Composer**

Download from [here](https://getcomposer.org) and put it on the **Chocolatey** folder.
Run from your terminal: `php composer.phar install`

### Migrating Database

You need `MariaDB` or `MySQL` to run **Chocolatey** you can install it:

#### Debian/Ubuntu

<pre>
apt-get install mariadb-server
</pre>

And configure it with `mysql_secure_installation` from your Terminal

#### CentOS

<pre>
yum install mariadb-server
</pre>

And configure it with `mysql_secure_installation` from your Terminal

### Configuring Database

You first need import the Arcturus Database Schema. You can get it from [here](https://bitbucket.org/Wesley12312/arcturus). Import the Database. If you don't know how import from **MySQL Command Line** you can install **phpMyAdmin**

#### Debian/Ubuntu

<pre>
apt-get install phpmyadmin
</pre>

#### CentOS

<pre>
yum install phpmyadmin
</pre>

Import arcturus-1.3.0.sql.

Now you need configure the `.env` file from **Chocolatey**. Make sure that you configured all Database Settings correctly.

After the Database Configuration run from the Terminal

<pre>
php artisan migrate
</pre>



