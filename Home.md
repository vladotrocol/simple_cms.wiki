# Guide to getting a rails app working properly on windows 7 with mysql and git

## Ruby

* I got `Ruby 2.14(x86)` from [here](http://rubyinstaller.org/downloads/).
* **IMPORTANT** get the 32-bit version even if you have a 64-bit system, otherwise it is more difficult to get all components working together.
* Make sure all the following components are also x86
* Also check all boxes to add Ruby to PATH, install TDK support and associate any existing ruby files to ruby.

## Ruby Development Kit

* I got `DevKit-mingw64-32-4.7.2-20130224-1151-sfx.exe` for 32 bits only from [here](http://rubyinstaller.org/downloads/)
* Extract to C:\DevKit
* Open CMD and navigate to c:\Devkit
* Run `ruby dk.rb init` to initialize and generate `config.yml`
* Open `config.yml` and check if you have a line like this: `-C:\Ruby21` if not add it yourself using the correct path to your ruby install directory (don't forget the `-`)
* In CMD now run `ruby dk.rb install`
* To check the installation run the following command: `gem install json --platform=ruby` next run `ruby -rubygems -e "require 'json'; puts JSON.load('[42]').inspect"`to confirm. The return should be `[42]`.
* If you run in any trouble check the dev-kit documentation [here](https://github.com/oneclick/rubyinstaller/wiki/Development-Kit)
* If you run into an ssl error when trying to install gem read [this](https://gist.github.com/luislavena/f064211759ee0f806c88)

## MYSQL

* Download the MYSQL Community Server 5.6 MSI Installer from [here](http://dev.mysql.com/downloads/mysql/)
* To get the reccommended version make sure you have AdBlock paused
* Make sure you install all dependencies either automatically (such as Visual Studio 10) or manually (Python3.4 from [here](https://www.python.org/downloads/))
* Don't forget to add a password to your database

## MYSQL2 GEM

* This gem connects Ruby (therefore rails) to MYSQL
* To install it you first need the x86 mysql server and the x86 ruby installed.
* Now in CMD try running `gem install mysql2`
* You will probably get a vague error message then try copying the `libmysql.dll` file from `MySQL\MySQL Server 5.6\lib` to `Ruby21\bin` and run the install command again
* If you keep getting the error try changing the install command to something similar to this: `gem install mysql2 -- '--with-mysql-lib="C:/Program Files (x86)/MySQL/MySQL Server 5.6/lib" --with-mysql-include="C:/Program Files (x86)/MySQL/MySQL Server 5.6/include" --with-mysql-dir="C:/Program Files (x86)/MySQL/MySQL Server 5.6/"'` and make sure you don't forget the `'` at the end and make sure you use `/` instead of `\`

or.. http://dev.mysql.com/downloads/connector/c/
or http://stackoverflow.com/questions/19014117/ruby-mysql2-gem-installation-on-windows-7

## Rails Gem

* Install rails using `gem install rails --no-ri -- no-rdoc`
* The latter options request the documentation not to be installed on the local machine (it is also available online)

## Install Git and Github app

* Download, install and configure using your github account details the github app from [here](https://windows.github.com/)
* I also recommend you change the default command line tool from Powershell to Git Bash. 

## Creating and running an app successfully

* Generate a new rails application by navigating to your desired folder and running `rails new app_name -d mysql` which says generate an new rails app called `app_name` using the `mysql` database instead of the default `sqlite`
* Once the app file structure is created open the `database.yml` and specify the database username and passowrd in the configuration
* The next step is to either comment out the current database in the `database.yml` file or create the actual database in the `mysql console`
* To access the `mysql console` go to command promt and run the command `mysql -u root -p` then type your password
* To create the database run `CREATE DATABASE app_name_development;` in the `mysql console`
* Once the database is created you can access your app by quitting the `mysql console` by typing `exit`, navigating to your rails app folder and running `rails start` command. 
* Once the server started go to your internet browser and navigate to `localhost:3000` 

## Creating a git repository with the rails app files

* Go to [github website](www.github.com) and create a new repository on your account.
* Copy the `HTTPS` link which should look like this: `https://github.com/username/repository_name.git`
* Open `Git Bash` (`Git Sshell`) and navigate to your rails app
* Run `git init` to initialize the repository
* Run `git add .` to add your files to the current commit
* Run `git commit -m "commit description here"` to commit the changes
* Rails generates a `git.ignore` file for you
* Add a remote repository using the command `git remote add origin https://github.com/username/repository_name.git`
* Then push to the remote `git push origin master`