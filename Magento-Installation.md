# CoreMedia LiveContext: Custom eCommerce Integration for Magento

## Description

This module is a guide to integrating CoreMedia LiveContext with Magento Commerce system. For more information, see the repository README.

This document is a walk-through to setup a Magento machine and to integrate the CoreMedia widgets into the Magento system. We've tested this with [Magento Open Source](https://magento.com/products/open-source) Version 2.1.7. 

## Documentation

#### Magento Setup

The documentation assumes that the reader has a Centos7 machine with Apache and Mysql installed. 

The first thing to be done is to configure the Apache server. Verify you have apache installed.

`httpd -v`

Configure the `etc/httpd/conf.d/vhost.conf` file or create the file in case there is no file created. Add the following content in the file. You could change the path of the `Directory`to reflect the path where the Magento would be installed. Here we have used the default installation paths. 


    <Directory /var/www/html/example.com/public_html>
    Require all granted
    </Directory>
    <VirtualHost *:80>
    ServerName example.com
    ServerAlias www.example.com
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html/example.com/public_html

    ErrorLog /var/www/html/example.com/logs/error.log
    CustomLog /var/www/html/example.com/logs/access.log combined

    <Directory /var/www/html/example.com/public_html>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride All
    </Directory>

    </VirtualHost>

Note that the SSL config given is just a snippet that is to be included in a fully-fledged _VirtualHost_ configuration for SSL. For more information, see the [centOS Wiki](https://wiki.centos.org/HowTos/Https).

Restart the Apache server : 
`service httpd restart`

To make the website accessible via https, install SSL on the machine `yum install mod_ssl`. You will have to restart the firewall and also unmask the firewall in case it fails to restart. The configuration for the port 443(SSL) could  be done in the `etc/httpd/conf.d/ssl.conf` file. Excerpt of the ssl.conf file is given below and restart the Apache server.

     <VirtualHost _default_:443>
     ServerName example.com
     ServerAlias www.example.com
     ServerAdmin webmaster@localhost
     DocumentRoot /var/www/html/example.com/public_html
 
     ErrorLog /var/www/html/example.com/logs/error.log
     CustomLog /var/www/html/example.com/logs/access.log combined
 
     <Directory /var/www/html/example.com/public_html>
         Options Indexes FollowSymLinks MultiViews
         AllowOverride All
     </Directory>
     .....
     </VirtualHost>
     
     
In case you have not installed MySQL, run the following commands to install MySQL. 
     
     sudo wget http://dev.mysql.com/get/mysql57-community-release-el7-7.noarch.rpm -P /tmp/
     sudo yum localinstall /tmp/mysql57-community-release-el7-7.noarch.rpm
     sudo yum update
     sudo yum install -y mysql-community-server
     
     //Start the MySQL daemon
     sudo systemctl start mysqld
     
When starting the MySQL for the first time, a temporary password is generated for root access. Use the following command to retrieve the temporary password from the log file. Use the password to login to MySQL shell.

     sudo grep 'temporary password' /var/log/mysqld.log

Create the new password by executing the `mysql_secure_installation` script from the console. Give the old password and set the new password of your choice. Now login to the MySQL shell with the new password

     mysql -u root -p

Change the _root_ password in MySQL shell (including allowance for weak passwords - 8 chars min):
```
SET GLOBAL validate_password_policy=LOW;
alter user 'root'@'localhost' identified by '***';
```
     
We have to create a Magento Database and set permissions for the database. Run the following script in the MySQL shell and exit the MySQL shell.

     CREATE DATABASE magento;
     CREATE USER 'magento' IDENTIFIED BY 'P@ssword1';
     GRANT ALL PRIVILEGES ON magento.* TO 'magento';
 

The next step is to install PHP 7. CentOS7 default repository comes with PHP 5 which is not compatible with Magento2. Run the following commands inorder to install PHP 7 and restart the Apache server after the installation.

     sudo wget http://dl.iuscommunity.org/pub/ius/stable/CentOS/7/x86_64/ius-release-1.0-14.ius.centos7.noarch.rpm -P /tmp
     sudo yum localinstall /tmp/ius-release-1.0-14.ius.centos7.noarch.rpm
     sudo yum update
     sudo yum install php70u php70u-pdo php70u-mysqlnd php70u-opcache php70u-xml php70u-mcrypt php70u-gd php70u-devel php70u-mysql php70u-intl php70u-mbstring php70u-json php70u-iconv
     sudo mkdir /var/log/php
     sudo chown apache /var/log/php
     
There is a possibility to check if everything PHP is active and installed correctly. Create a file `/var/www/html/example.com/public_html/phpinfo.php` with the following content. Access the page from the browser to see the PHPAdmin page. 

    <?php phpinfo(); ?>
    
Once you have found that everything is working delete the file from the folder. 
    
The next step is to install Magento in the machine. Download the latest version of Magento with sample data from the official Website. Make sure to choose the option ending with `.tar.gz` extension. Since you have downloaded the Magento on your local machine, copy the file to the remote Centos machine via `scp`

     scp /path/on/local/Magento-CE-2.*.tar.gz user@yourhost:~/
     
Now navigate to the path which is mentioned in the `vhost.conf` file. In the default settings it is the following

     cd /var/www/html/example.com/public_html
     
Now you have to extract the Magento in this folder. First move the tar.gz file to the location and extract with the following commands.

      sudo mv ~/Magento-CE-2.*.tar.gz .
      sudo tar -xvf Magento-CE-2.*.tar.gz
  
It is necessary to create a Magento user and give permissions to run the software. For simplicity the user is called `Magento` and add the user to the group `Apache`. 

      sudo useradd magento
      sudo usermod -g apache magento
      
The following commands are to be executed in order and the first two commands takes some time to execute. Make sure you are in the Magento installation directory. Once every commands are executed restart the Apache server.

     sudo find var vendor pub/static pub/media app/etc -type f -exec chmod g+w {} \;
     sudo find var vendor pub/static pub/media app/etc -type d -exec chmod g+ws {} \;
     sudo chown -R magento:apache .
     sudo chmod u+x bin/magento
     
In order to install the Magento, switch to Magento user and navigate to the folder bin. And then run the Magento installation command.

    sudo su magento
    cd bin
    ./magento setup:install --admin-firstname="FName" --admin-lastname="LName" --admin-email="your@email.com" --admin-user="admin" --admin-password="CoreMedia@2017" --db-name="magento" --db-host="localhost" --db-user="magento" --db-password="CoreMedia@2017"

Change the parameters for the installation for your convenience. The follwoing is a shorrt description about the parameters.

   - admin-firstname / admin-lastname - This will set the full name of your admin user. Replace these with your name if you’ll be the administrator.
   
   - admin-email - This is your email for resetting passwords and receiving admin notifications.
    
   - admin-user / admin-password - These are your login credentials for the Magento admin control panel. Be sure to set a secure password here and store it in a safe place. Note that the Magento script requires you to use both letter and number characters in your password, and will return an error if you do not.
    
   - db-name - This is the name of the database you set up in MySQL.
    
   - db-host - If you’re running Magento on the same server as its database, use localhost here. If not, this value will be the hostname of the server on which your database lives.
    
   - db-user - This is the MySQL database user you set up previously. In our example, we called it magento but if you chose a different name, use that here instead.
    
   - db-password - This will be the password you configured for the magento MySQL user.
 
 The installation script takes some time and at the end of the execution of the scripts, you will see success messages. Take a note of the Magento Admin URI. 

Before using this URI to login to the Admin panel of Magento System, set the base URL: 

    sudo bin/magento setup:store-config:set --base-url=http://www.example.com

 Use the `admin-username` and `admin-password` to login to the Magento system on your browser.
 Now you are good to exit from the magento user and login back as the root.
 
Magento uses `cron` to perform its tasks. When you have logged in the Admin panel in the browser you would have seen the error saying cron jobs are not set.

     sudo crontab -u magento -e

It opens an file and add the following lines to the end of the file. 

     * * * * * /bin/php /var/www/html/example.com/public_html/bin/magento cron:run | grep -v "Ran jobs by schedule" >> /var/www/html/example.com/public_html/var/log/magento.cron.log
     * * * * * /bin/php /var/www/html/example.com/public_html/update/cron.php >> /var/www/html/example.com/public_html/var/log/update.cron.log
     * * * * * /bin/php /var/www/html/example.com/public_html/bin/magento setup:cron:run >> /var/www/html/example.com/public_html/var/log/setup.cron.log

To check if the cron is configured correctly logout of the admin panel and login back. Now you should not see any error notifications regarding cron. 

It is also advisable to configure the X-Frame options to enable Studio preview or Disable Iframe policy. Edit the `/var/www/html/example.com/public_html/app/etc/env.php` to set the X-Frame options to `*`
(The value is invalid, but since there is no way to whitelist all URLs this seems the only way to disable this security policy completely.)

    'x-frame-options' => '*',
    
It is also better to restrict the write access to the `app/etc` folder.

     sudo find app/etc -type f -exec chmod g-w {} \;
     sudo find app/etc -type d -exec chmod g-ws {} \;
     
Now you can visit the Luma site(Magento demo website) from the browser. 
    
#### Adding the Magento LC Connector

In order to get the CMS components in the Luma Site there are a few steps to be performed. 
First copy the folder magento-connector into your remote machine: (module _magento-connector_ in the checked-out sources from _https://github.com/CoreMedia/coremedia-magento-integration.git_)
`path/to/workspace/modules/extensions/magento/magento-connector`.
You can create a zip file of the folder and copy it to the remote machine using scp.

Unzip the folder in `/var/www/html/example.com/public_html/app/code`. Make sure the following folder contents exist:
```
drwxr-xr-x 3 magento apache   26 Dec  4 08:50 CoreMedia
-rw-r--r-- 1 magento apache 1177 Dec  4 08:50 coremedia_widget_instance_export.sql
```

Now you have all the PHP files for the customization of Magento with Coremedia Components. 
For the changes to take effect run the following commands after navigating to `/var/www/html/example.com/public_html`.

     bin/magento setup:upgrade
     bin/magento cache:clean
     bin/magento cache:flush

Login to the admin panel in the browser and you can see the Coremedia LiveContext configuration in the tab `Stores/Configuration`. 

If you do not have your own CoreMedia system, you can use our testsystem to retrieve CoreMedia fragments. 
In the backend configuration, set the hostname to `labs.coremedia.com` with the path `/magento/fragments`.  

This enables to get the Coremedia content in the Luma Site.

##### Creating Widgets

There is a SQL Script provided in the Magento Connector folder. 
You could simply run the SQL Script to create widgets but only if you have not customized your Magento widgets. 
After running the scripts jump to Step 2 of Creating Widget to add the layout for the Widgets created.

> Step 1: Navigate to Content and click on Widgets. Add a new widget with the following properties. 

- Type : Coremedia Content Widget
- Design Theme : Magento Luma
- Widget Title :  Coremedia Home Widget
- Assign to Stores : All Stores Views
- Sort Order : 0

> Step 2 : Adding Layout update. For user using the script, select the Coremedia Home Widget from the list of Widgets and add the following details.
 - Display on : Specified Page
 - Page : CMS Home Page
 - Container : Main Content Top
 
>Step 3 : Click on Widget options in the side navigation bar under WIDGET. When using SQL script its already set, but you can still verify.
- Placement : Header
- View : <Blank>
- Save
- Clear cache to view changes

Similary create all other Widgets with the following properties. In the initial set up only two Widgets are necessary

  - Type : Coremedia Content Widget
  - Design Theme : Magento Luma
  - Widget Title :  Coremedia Category Widget
  - Assign to Stores : All Stores Views
  - Sort Order : 1
  - Display on : Anchor Categories
  - Categories : All
  - Container : Main Content Top
  - Placement : Main
  - View : <Blank>
  
##### Home Page Customization

For displaying the Coremedia Content on the Home page:

  - Select Home Page Block from Content/Blocks
  - Above the content add a Magento WIdget
  - Select the Coremedia Content Widget with the placement header. 
  
Now you will be able to see the Coremedia blocks in the Home page of the Luma website. In any case the changes are not visible, clear the cache. 


##### Creating the CoreMedia Page

For displaying complete CoreMedia pages, you need to setup a corresponding content page in the Magento system:

  - Go to the Content > Pages section of the Magento administration
  - Create a new page
  - Set the page title to 'CoreMedia Page'
  - In the Content section, add 1 CoreMedia Widgets with placements 'main'. Leave the view name empty.
  - In the Design section, choose '1 Column' layout
  - In the Search Engine Optimization section, set the URL key to 'cm-page'
  
  
Now you will be able to see Coremedia Fragments in the Luma Site. Navigate to the `Women` tab to see another fragment.

##### Disable Breadcrumb on Pages

Since SEO features are not yet implemented for the CoreMedia LiveContext Connector for Magento, you should disable
the breadcrumb for content pages. You can do that using the Magento administration:

  - Got to Stores > Configuration > General > Web > Default Pages
  - Disable the setting for 'Show Breadcrumbs for CMS Pages'


**The Mangento LC connector supports dev sugar via cookies: cmFragmentHost=<YOUR_IP>:40980**

**Additional Guidelines**

In case you have forgotten to take a note of the adminuri, navigate to  `var/www/html/example.com/public_html/bin/` and type in the following command

     ./magento info:adminuri

 
And for all other problems the support@coremedia.com is always there at your disposal :)
