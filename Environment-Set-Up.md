## Download and install the required software (all free)

* VirtualBox
* Vagrant

## Create a local development space

* Create a folder anywhere on your machine
* Download the Vagrantfile included in this repo
* Place the Vagrantfile into the folder you created
* Open up Terminal (applications/utilities)
* Navigate to that folder within terminal
* `$ cd <PATH TO FOLDER>`
* Once in the folder, start vagrant
* `$ vagrant up`
* This will create a virtual box automatically
* Continue the set up process by going into the newly created virtual box
* `$ vagrant ssh`
* Once done you may exit the virtualbox
* `$ exit`

## Configure your Dev Box 
* Update Ubuntu `$ sudo apt-get update`
* Install Apache 2 `$ sudo apt-get install apache2`
* Install PHP 5.5 `$ sudo apt-get install php`
* Install and run all MySQL versions `$ sudo apt-get install mysql-client-core-5.6`
* `$ sudo apt-get install mysql-client`
* `$ sudo apt-get install mysql-server`

## Start up the MySQL Server
* `$ sudo mysql start`
* Additional helpful commands `$ sudo service mysql status`
* `$ sudo service mysql restart`
* `$ mysql -u root -proot`
* `$ showdatabases;`
* `$ select host from mysql.user;`
* `$ mysqldump -u root -p[root_password] [database_name] > dumpfilename.sql``

## Access to Database via localhost 
* Allow access to mysql on virtualbox from localhost (Sometimes may need to restart server and do this command again)
* `$ mysql -u root —proot -e "GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY '' WITH GRANT OPTION; FLUSH PRIVILEGES;"`

### Find the IP address for the MySQL server 
* `cat - shows contents of text file | grep - searches for value of given key`
* `cat /etc/mysql/my.cnf | grep bind-address`

## Connect Via Sequel Pro MySql Host: 127.0.0.1
* `Database username (mine): root`
* `Database passowrd (mine): root`

## Github connection with local 2FA
* Remember to use Personal Access Tokens: https://github.com/settings/tokens


IP: 127.0.0.1
Username: vagrant
Password: vagrant (or insecure_private_key)
Port: 2222