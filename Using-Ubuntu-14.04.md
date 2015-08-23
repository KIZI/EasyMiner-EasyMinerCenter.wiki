If you want to install EasyMinerCenter on a blank installation of Ubuntu, you can follow the steps described on this page. This help could be usefull also for re-configuration of another linux installation. The installation progress is customized for the latest release of *Ubuntu 14.04 LTS*

##Install Apache, PHP and MySQL
For installation of this "web triade", you can use packages from the standard repositories:
```bash
apt-get update
sudo apt-get install apache2
sudo apt-get install php5
sudo apt-get install mysql-server
```
During the installation of *mysql-server*, you will be asked to input a password for the user *root*. Please remember it.

###Configure Apache


###Install required PHP extensions
The application requires some PHP extensions, that are not allowed directly after the plain installation of PHP. The presence of these extensions is checked also on the start of the [[Installation wizard]].

The **extensions curl**, **xsl** and **mysql** can be installed and configured simple by using apt-get commands:
```bash
sudo apt-get install php5-curl
sudo apt-get install php5-xsl
sudo apt-get install php5-mysql
```
In case that the installation does not enable the required module (you will see an error in the installation wizard), you can activate them using the commands:
```bash
sudo php5enmod curl
sudo php5enmod xsl
sudo php5enmod mysql
```

The application also requires **extension mcrypt**. You can try to install it using:
```bash
sudo apt-get install php5-mcrypt
```
Possibly, you can get the error message "*Unable to locate php5-mcrypt*". The extension mcrypt is not located in the default Ubuntu repository, but in the repository *universe*. Please use these commands:
```bash
sudo add-apt-repository universe
sudo apt-get update
sudo apt-get install php5-mcrypt
sudo php5enmod mcrypt
```

After the installation of extensions, you have to **restart the server**:
```bash
sudo service apache2 restart
```




