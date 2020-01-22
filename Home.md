## Install instructions

1. **EasyDeployBundle:** Install EasyDeployBundle on your Symfony project. See instructions at: https://github.com/EasyCorp/easy-deploy-bundle

Note: EasyDeployBundle does not handle deploys from local Windows operating systems to Linux Server systems. The remote commands will fail because EasyDeployBundle reads what the local operating system is and uses those commands and directory syntax when creating its remote commands. This is the case for Jelasic's PHP/Apache environment. Therefore, if you operate on a windows system, you'll need to install Windows Subsystem for Linux or WSL and then Ubuntu or similar. See instructions [here](https://github.com/tlarsonlgdor/deploy-symfony2jelastic/wiki/Linux-Environment-on-Windows).

2. **deploy-symfony2jelastic file:** EasyDeployBundle creates a directory under your project's config directory called prod. In that folder you can customize deploy files to direct the process that the bundle's deployers follow. Paste the deploy.php file in this repository to this prod folder. Overwrite or rename any existing deploy.php file that is already there. **Follow the instructions in the deploy.php file to configure this file before using.**

3. **.htaccess File:** Before running the deploy, you have to add Symfony's apache pack to your project. Run 
```
composer require symfony/apache-pack
```
An .htaccess file will be added to your project's public folder during this run. **You must un-hide this file by renaming it to simply htaccess (without the dot).** It will be copied normally during the deploy process. The deployer will make it hidden again. 

4. **Environment Variables:** Follow proper .env folder guidelines as indicated [here](https://symfony.com/doc/current/components/dotenv.html). This deploy will automatically run the `composer dump-env prod --no-interaction` command after deployment Don't put sensitive variables in this folder. Instead, add custom environment variables for sensitive information to Jelastic's environment  as instructed [here](https://docs.jelastic.com/custom-environment-variables). 

5. **Webpack Encore:** If you use Webpack Encore and need to do a production build for the deploy, follow the instructions [here](https://github.com/tlarsonlgdor/deploy-symfony2jelastic/wiki/Webpack-Encore-Setup#webpack-encore). You will also need to install rsync. rsync comes globally installed with many Linux systems.

6. **Configure Apache httd.conf file:** You need to modify Apache's httd.conf file using the instructions [here](https://docs.jelastic.com/name-based-apache-virtual-host). For this deployer, the Virtual Host will look something like:

```
<VirtualHost *:80>

    # WEBSOCKETS SUPPORT
    # Read Jelastic documentaion for more detailed steps how to configure that.
    #<Location /ws>
    #    ProxyPass ws://127.0.0.1:<PORT>
    #    ProxyPassReverse ws://127.0.0.1:<PORT>
    #</Location>
   
    ServerAdmin webmaster@domain.com
    DocumentRoot /var/www/webroot/current/public
    ServerName your_domain.com
    ServerAlias *
    
    <Directory /var/www/webroot/current/public>
        # enable the .htaccess rewrites
        AllowOverride All
        Require all granted
        Allow from All
    </Directory>
    ErrorLog /var/www/webroot/apachelogs/project_error.log
    CustomLog /var/www/webroot/apachelogs/project_access.log combined

</VirtualHost>
```
When SSL is turned on and using Let's Encrypt, redirect all traffic to https using the below virtual hosts instead of the above:
```
<VirtualHost *:80>
    ServerName your_domain.com
    Redirect permanent / https://your_domain.com/
    DocumentRoot /var/www/webroot/current/public
   
    <Directory /var/www/webroot/current/public>
        # enable the .htaccess rewrites
        AllowOverride All
        Require all granted
        Allow from All
    </Directory>
    ErrorLog /var/www/webroot/apachelogs/project_error.log
    CustomLog /var/www/webroot/apachelogs/project_access.log combined
</VirtualHost>

<VirtualHost _default_:443>

    # WEBSOCKETS SUPPORT
    # Read Jelastic documentaion for more detailed steps how to configure that.
    #<Location /ws>
    #    ProxyPass ws://127.0.0.1:<PORT>
    #    ProxyPassReverse ws://127.0.0.1:<PORT>
    #</Location>
   
    ServerAdmin webmaster@domain.com
    DocumentRoot /var/www/webroot/current/public
    ServerName secure.your_domain.com
    ServerAlias *
    
    <Directory /var/www/webroot/current/public>
        # enable the .htaccess rewrites
        AllowOverride All
        Require all granted
        Allow from All
    </Directory>
    ErrorLog /var/www/webroot/apachelogs/project_error.log
    CustomLog /var/www/webroot/apachelogs/project_access.log combined

</VirtualHost>
```

7. See all the deploy options at the [easy-deploy-bundle](https://github.com/EasyCorp/easy-deploy-bundle) site. For example, you can use `php bin/console deploy -v` to get logging info in terminal, which is nice for keeping track of deployment progress.