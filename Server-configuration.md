TODO

#PHP Configuration
PHP configuration is written in the file **php.ini**. The file is usually located in the php directory (in subdirectory apache2). On ubuntu/debian system the default path is */etc/php5/apache2/php.ini*.
You can modify directly this configuration file, or you can configure the constants using .htaccess file in the application root.

##How to enable an extension?
In the php.ini file, there is a list of extensions. The application requires extensions, which are usually included in the PHP installation. Possibly, you can only uncomment the line starting with *extension=...*, which contains the name of the required extension.

On linux systems, the extensions are usually enabled after the installation of the package with the extension (for example using "*sudo apt-get install php5-curl*"). You can also use the application *php5enmod*.