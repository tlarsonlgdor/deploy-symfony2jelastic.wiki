## Install instructions

1. Install EasyDeployBundle on your Symfony project. See instructions at: https://github.com/EasyCorp/easy-deploy-bundle

Note: EasyDeployBundle does not handle deploys from local Windows operating systems to Linux Server systems. The remote commands will fail because EasyDeployBundle reads what the local operating system is and uses those commands and directory syntax when creating its remote commands. This is the case for Jelasic's PHP/Apache environment. Therefore, if you operate on a windows system, you'll need to install Windows Subsystem for Linux or WSL and then Ubuntu or similar. See instructions [here](https://github.com/tlarsonlgdor/deploy-symfony2jelastic/wiki/Linux-Environment-on-Windows).

2. EasyDeployBundle creates a directory under your project's config directory called prod. In that folder you can customize deploy files to direct the process that the bundle's deployers follow. Paste the deploy.php file in this repository to this prod folder. Overwrite or rename any existing deploy.php file that is already there. 

3. Before running the deploy, you have to add Symfony's apache pack to your project. Run 
```
composer require symfony/apache-pack
```
A .htaccess file will be added to your project's public folder. **You must rename this file to simple htaccess (without the dot)** so that is not hidden and will be copied normally during the deploy process. The deployer will make it hidden again. 

4. Follow proper .env folder guidelines as indicated [here](https://symfony.com/doc/current/components/dotenv.html).