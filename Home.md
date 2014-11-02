# Guide to getting a rails app working properly on windows 7

## Ruby

* I got ruby 2.14(x86) from [here](http://rubyinstaller.org/downloads/).
* **IMPORTANT** get the 32-bit version even if you have a 64-bit system, otherwise it is more difficult to get all components working together.
* Make sure all the following components are also x86

## Ruby Development Kit

* I got DevKit-mingw64-32-4.7.2-20130224-1151-sfx.exe for 32 bits only from [here](http://rubyinstaller.org/downloads/)
* Extract to C:\DevKit
* Open CMD and navigate to c:\Devkit
* Run `ruby dk.rb init` to initialize and generate `config.yml`
* Open `config.yml` and check if you have a line like this: `-C:\Ruby21` if not add it yourself using the correct path to your ruby install directory (don't forget the `-`)
* In CMD now run `ruby dk.rb install`
* To check the installation run the following command: `gem install json --platform=ruby` next run `ruby -rubygems -e "require 'json'; puts JSON.load('[42]').inspect"`to confirm.
* If you run in any trouble check the dev-kit documentation [here](ruby -rubygems -e "require 'json'; puts JSON.load('[42]').inspect")
