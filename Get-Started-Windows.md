# How to get started on Windows

We use PhpStorm as our preferred editor and XAMPP for Apache and MySQL. This is a walk-through to help you install and that up.  If you use another editor or AMP setup, follow those install directions. 

## Create an account on BitBucket

Go to http://bitbucket.org and create an account. Make a note of your username.

## Install XAMPP
Download [XAMPP](https://www.apachefriends.org/download.html) with PHP 5.5 (we will eventually migrate to 5.6) and install it. These instructions assume you installed the program in C:\xampp (recommended).

Note that the only components that are required are Apache server, MySQL and PHP. You might want to include phpMyAdmin if you want to use it to browse the SQL database.

After installing, run the control panel and start Apache and MySQL. You might get a Windows Firewall warning about the server. You don't need to have the servers available externally, so you shouldn't need to make any firewall changes unless you have very strict rules.

## Install Git
Download [Git for Windows](https://git-scm.com/download/win) and install it. Pretty straight forward. Recommend using default settings unless you know what you are doing.

## Configure Git and Clone Project
Open Windows Explorer (Windows key-E) and navigate to C:\xampp\htdocs. Right click and click Git Bash.

In the Git Bash command window, type the following (replace "Your Name" and "Your Email" with your name and email address. Replace [username] with your bitbucket.org username).  The alias.lga (optional) allows you to type "git lga" and get a helpful but concise log listing.

        git config --global user.name "Your Name"
        git config --global user.email "Your Email"
        git config push.default simple
        git config --global alias.lga "log --graph --oneline --decorate --all"

Now type the following to get the Sportacus source code:

        mkdir sportacus
        cd sportacus
        git init
        git remote add origin https://[username]@bitbucket.org/jp31415926/sportacus.git
        git pull origin master
        cp app/config/parameters.yml.dist app/config/parameters.yml
        cp web/app_prod.php web/app.php

## Install Composer
Download and install the Composer script by typing this into the bash window:

        curl -sS https://getcomposer.org/installer | /C/xampp/php/php.exe

You will have to visit a couple of URLs to get OAuth tokens to download from github (TODO: roll this into bitbucket repo?)

## Download Symfony using Composer
Download Symfony and the other libraries needed for the project:

        /C/xampp/php/php.exe composer.phar update

## Create database and import database snapshot

        /C/xampp/mysql/bin/mysql.exe -u root

        create database sportacus;
        grant all privileges on sportacus.* to sportacus@localhost identified by 'sportacus1234';

## download database-backup.sql from somwhere

        /C/xampp/mysql/bin/mysql -u root sportacus < database-backup.sql

## Browse to http://localhost/sportacus/web
