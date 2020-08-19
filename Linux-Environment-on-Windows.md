## SET UP LINUX ENVIRONMENT ON WINDOWS

Set up Windows Subsystem for Linux (WSL) using one of the numerous online instructions. For example, [see here](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

_Note: Instructions below generally assume Ubuntu was the OS loaded. Other systems will be similar._

## Moving around Linux/Windows File System

You can access files between the two systems (they use the same file system). Here are techniques to move around between the two systems.

* If you load Ubuntu from the store, relative to the windows file system, the Linux file system root will be located at: C:\Users\my_linux_username\AppData\Local\Packages\CanonicalGroupLimited.UbuntuonWindows_########\LocalState\rootfs

* If you are in the Ubuntu bash, the windows files system is mapped to `/mnt`. Therefore, you can get to the windows drives using `cd /mnt` and Windows User files using `cd /mnt/c/Users/windows_user`. To get back to the Linux home user directory `cd /home/linux_username`, `cd ~`, or just `cd`. To get back to the root, keep typing `cd ..` till you get there or type `cd /`.

* In Windows shell, type `wsl` and hit return. It will automatically start up Linux for the folder you were currently in. You can generally run linux commands in the windows shell. However, it may throw file access errors (see next section).

## Windows/Linux File System Issues

Windows files meta data and Linux files meta data do not play well together. If you are getting permission errors in windows command console when operating in Linux, this is probably the problem. If you can't see or access a file in Linux, this is probably the problem. Some methods to avoid this issue:

* Generally, use Linux programs to modify Linux files and Windows programs to modify Windows files.
* If you want to move a file from Windows to Linux, use Linux shell (Ubuntu bash) to copy/move files to Linux instead of the Windows command line or a Windows program to do the moving. 
* You _can_ use a windows program to modify a file (i.e., you _can_ use Windows Explorer to move a file). However, you won't be able to see the file in Linux bash right after the move. Therefore, after doing the move, in the extreme, you can try running these commands:
```
sudo umount /mnt/c
sudo mount -t drvfs C: /mnt/c -o metadata
```
However, restarting the WSL service will rebuild the meta data or make the files visible. To restart the service, exit out of Ubuntu bash, goto windows services gui and restart LxssManager. Go back into Bash and you should see the file. If you still have access issues, try copying and moving the file using the Linux bash.
* Another technique you can employ is to do a copy and paste of the file in Linux bash after the move. This will fix the issue sometimes.
* Finally, using linux's chown and/or chmod commands might fix problems with access. Sometimes this is actually an issue with Linux/Ubuntu root versus linux_user permissions rather than windows/Linux file metadata issues. 

* Some websites claim that these issues only apply to files that exist in under the Linux root and that you should save your Linux files in your Windows directory. However, this writer hasn't tested that.

## BUILD YOUR SYMFONY ENVIRONMENT IN LINUX

Create a projects folder under your home dir: `/home/linux_username`

### Install PHP

To load PHP into the Linux environment using Ubuntu, using Ubuntu bash:

 ```
sudo apt-get update && sudo apt-get upgrade
sudo add-apt-repository ppa:ondrej/php
sudo apt-get install php-fpm php-mysql php-cli php-curl php-mbstring php-mcrypt php-xml php-zip php-intl curl git unzip php-cli
```
(The php extensions need to added as necessary to run the symfony environment. Some extensions may need to have a version specified. Find the highest version available.)

Check if php installed globally: `php -v`

### Install Composer

`cd ~ `
`curl -sS https://getcomposer.org/installer -o composer-setup.php `
`sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer`

Check if composer installed globally: `composer -v`

### Install git
Git needs to be installed so check if it already is using: `git --version`
if it isn't, install using apt

### Clone your Symfony Project and Install
Go to your projects folder and git clone your project into your projects folder and run `composer install --dev`. If you are using webpack encore, make sure nodejs is installed and run the proper encore build command.

### Add SSH keys to your Linux/Ubuntu environment
See [here](https://github.com/tlarsonlgdor/deploy-symfony2jelastic/wiki/SSH-into-Jelastic)

### Deploying the Project Using the Windows Subsystem for Linux
You treat the Symfony project you installed in the Windows Subsystem for Linux (WSL) as a project installed on another computer. After installing the EasyDeployPackage and adding the Deploy file from this repository to your project and configuring it, you deploy from your windows development environment by pushing all your changes to your repository, then pull them to your Windows Subsystem for Linux environment, and then run the deploy from the WSL's Linux/Ubuntu bash. You can also move your development environment completely to the WSL so you don't have to manage two different environments...