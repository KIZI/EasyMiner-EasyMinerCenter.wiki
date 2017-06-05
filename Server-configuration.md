On this page, you can find a help for configuration of Apache web server and PHP. If you want to install apache, PHP and MySQL on a linux server, you can use a complex [[installation help for Ubuntu 14.04|Using Ubuntu 14.04]].

## Apache Configuration

Remember: **You have to restart the web server service after the configuration modification!**
### Vhost
The virtual host (vhost) configuration is saved in the configuration file usually located in the folder **./sites-available/** in the apache directory (for example */etc/apache2/sites-available/default*). This is a structured file, in which you should find the the section leading to the web root directory (for example to the path */var/www*). In this directory section, there should be the following directives:

```xml
<Directory /var/www/>
  Options Indexes FollowSymLinks MultiViews
  AllowOverride All
  Order allow,deny
  Allow from all
  Require all granted
</Directory>
```

### Required modules
The application requires the modules **mod_rewrite** and **mod_headers** to be enabled. The lists of available and enabled modules are in the directories *./mods-available* and *./mods-enabled* in the Apache directory.

To enable an available, but currently disabled module, on linux system, you can use the command: "**sudo a2enmod** *module*", for example *sudo a2enmod rewrite*


## PHP Configuration
PHP configuration is written in the file **php.ini**. The file is usually located in the php directory (in subdirectory apache2). On ubuntu/debian system the default path is */etc/php5/apache2/php.ini*.
You can modify directly this configuration file, or you can configure the constants using .htaccess file in the application root.

Remember: **You have to restart the web server service after the configuration modification!**

On debian/ubuntu system, it can be done using the command: *sudo service apache2 restart*

### How to set a configuration directive?
#### Using php.ini file
In the php.ini file, there are configured the default values of constants. The configuration constants are written on separate lines in the form "**constant = value**". For example: *max_execution_time = 120*

If the constant value is a memory size, the value should be written as integer with the unit M (representing MiB), for example: *memory_limit = 128M*

If the constant value is a time, the value is written in seconds as integer.
#### Using .htaccess
The .htaccess file is located in the application root directory and its directives are valid for all subdirectories. This file can be used also for modification of PHP configuration constants.

The directives in .htaccess file are written on separate lines in the form: **php_value constant value**. For example: *php_value max_execution_time 120*

### How to enable an extension?
In the php.ini file, there is a list of extensions. The application requires extensions, which are usually included in the PHP installation. Possibly, you can only uncomment the line starting with **extension=...**, which contains the name of the required extension. The comments are written after the semicolon (;).

On linux systems, the extensions are usually enabled after the installation of the package with the extension (for example using "*sudo apt-get install php5-curl*"). You can also use the application *php5enmod*.