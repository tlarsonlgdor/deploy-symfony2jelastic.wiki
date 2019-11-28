# Set up a Linux environment on Windows and then rebuild your symfony project in that environment

## SET UP LINUX ENVIRONMENT ON WINDOWS

1. Set up Windows Subsystem for Linux (WSL) using one of the numerous online instructions. For example, [see here](https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/).

Instructions below generally assume Ubuntu was the OS loaded. Other systems will be similar.

2. The WSL to Windows file system is weird. You can access files between the two systems (they use the same file system). Here are techniques to move around between the two systems.

    a. If you load Ubuntu from the store, its system is located at: C:\Users\my_linux_username\AppData\Local\Packages\CanonicalGroupLimited.UbuntuonWindows_########\LocalState\rootfs\home\my_linux_username

    b. If you are in the Ubuntu bash in your root directory, you can get to the windows drives using: `cd /mnt` or Windows User files using `cd /mnt/c/Users/me_the_user`. To get back to the Linux home user directory `cd /home/mylinuxusername` or simply `cd ~`.

    c. In Windows shell, type `wsl` and hit return. It will automatically start up Linux for the folder you were currently in. You can generally run linux commands in the windows shell. However, it may throw all kinds of access errors. It is probably better to use the Ubuntu shell for linux and keep linux programs and files separate from windows programs and files.

3. Windows files meta data and Linux files meta data do not play well together. If you are getting permission errors in windows command console when operating in Linux, this is probably the problem. If you can't see or access a file in Linux, this is probably the problem. Some methods to avoid this issue:

* Generally, use Linux programs to modify linux files and window programs to modify windows files.
* Use Linux shell to copy/move files to Linux instead of Windows command line or windows program. 
* You can use a windows program to modify a file (i.e., you _can_ use Windows Explorer to move a file). However, you won't be able to see the file in Linux bash. Therefore, after doing so, you can try running these commands:
```
sudo umount /mnt/c
sudo mount -t drvfs C: /mnt/c -o metadata
```
But that seems extreme! You can also restart the WSL service. To restart the service, exit out of Ubuntu bash, goto windows services gui and restart LxssManager. Go back into Bash and you should see the file.

* Some websites claim that these issues only apply to files that exist in under the Linux root and that you should save your Linux files in your Windows directory. However, I haven't tested that.

## BUILD YOUR SYMFONY ENVIRONMENT IN LINUX

1. Create a projects folder under your home dir: `/home/my_linux_username`

2. To run symfony projects in this Ubuntu/Linux environment, You'll need to install php first, then composer.

3. Then to load php into the Linux environment:

 ```
sudo apt-get update && sudo apt-get upgrade
sudo add-apt-repository ppa:ondrej/php
sudo apt-get install php-fpm php-mysql php-cli php-curl php-mbstring php-mcrypt php-xml php-zip php-intl curl git unzip php-cli
```
(The php extensions need to added as necessary to run the symfony environment. Some extensions may need to have version specified.)

1. check if php installed: php -v
---------------------------------------------------------
To install composer:

cd ~ 
curl -sS https://getcomposer.org/installer -o composer-setup.php 
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer

test with composer -v
--------------------------------------------
git needs to be installed so check with: git --version
if it isn't, install using apt

Then git clone your project into your projects folder and run composer install. If you are using webpack encore, make sure nodejs is installed and run the proper encore build command for Symfony.
© 2019 GitHub, Inc.
Terms
Privacy
Security
Status
Help
Contact GitHub
Pricing
API
Training
Blog
About

