# Installation

The php-node framework currently requires a _AMP stack to work (Linux not required), may supports others in the future.

## 1. Apache

Requires rewrite module, [2.2](http://httpd.apache.org/docs/2.2/mod/mod_rewrite.html) or [2.4](http://httpd.apache.org/docs/2.4/mod/mod_rewrite.html).

### Linux

Here is a few example in popular distros.

- `yum install apache2`
- `pacman -S apache`
- `apt-get install apache2`

Then go to the virtual host configuration file of your distro and get started, usually it can be done by `service httpd start` or `service apache2 start`. Some distro provides the `apachectl` binary, you can also try `sudo apachectl start`.

### Darwin (Mac OS X)

They are installed by default, head to `/etc/apache2/extra/httpd-vhosts.conf` to setup your site. Apache in OSX is controlled by `apachectl`, just type in `sudo apachectl start` in Terminal and you should be good.

Note that since Yosemite the bundled apache is of version 2.4, while most of the stable repo in linux world are still in 2.2. The configuration syntax in 2.4 is a bit different, see the apache website for more information.

### Windows

Just install [xampp](https://www.apachefriends.org/), I don't bother working with Windows.

## 2. PHP

Optionally, the [yaml](https://pecl.php.net/package/yaml) module for file based configurations.

### Linux

Just install with your package manager.

### Darwin (Mac OSX)

Head to [this site](php-osx.liip.ch) and run their shell script, and you're done.

### Windows

<http://php.net/> has an installer for you.

## 3. MySQL

MySQL has not been extensively tests with multiple versions, the version when php-node is built is 5.2, all succeeding versions should work.

### Linux

Install MySQL from your package manager, command will look like this

- `yum install mysql-server`
- `pacman -S mysql`
- `apt-get install mysql-server`

### Darwin (Mac OSX)

MySQL [Mac OS Installation](http://dev.mysql.com/doc/mysql-macosx-excerpt/5.5/en/macosx-installation.html) page will have instructions for download and setup.

### Windows

MySQL [Wwindows Installation](http://dev.mysql.com/doc/mysql-windows-excerpt/5.1/en/windows-installation.html) page will have instructions for download and setup.