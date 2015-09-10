#Step 2: Install the gedcomx-php SDK

## Prerequisites

Prior to installing the GedcomX PHP SDK you must install the following components.

* [PHP 5.5+](http://php.net/manual/en/install.php) (The language of this SDK)
  * *You can install PHP using pre-built environments such as [WAMP Server](http://www.wampserver.com/) (Windows), [XAMPP](https://www.apachefriends.org/) (Windows), [MAMP](https://www.mamp.info/en/) (OS X), or [Vagrant](http://vagrantup.com/) (Any OS).*

* [Git](http://git-scm.com/downloads) (Versioning system for coding)
* [Composer](https://getcomposer.org/doc/00-intro.md) (PHP Packages Manager)

    **Notes to Mac Developers:** 
  * Mac developers might need to install the Xcode developer tools as part of this process. 
  * Mac developers may need to set the `date.timezone` in /etc/php.ini to avoid seeing errors. See [PHP time zones](http://php.net/manual/en/timezones.php) to locate your time zone. For example, 
  ```
    `date.timezone = "America/Denver"` 
  ```

You can verify that each of the required components is installed by running the following commands one line at a time, at your command line or command prompt:
```
php -v
composer --version
git --version
```

## Installation Steps

**NOTE:** You only need to install the SDK one time for each PHP project you set up. 

The GedcomX PHP SDK uses [composer](https://getcomposer.org) to manage dependencies. These instructions assume that you have installed [Composer globally](https://getcomposer.org/doc/00-intro.md#globally).

To activate Composer and install the gedcomx-php SDK library, do **one** of the following steps:

* Run the following command in a command prompt from the root of your project:

    ```
    composer require gedcomx/gedcomx-php
    ```

* Add the following configuration to your composer.json file then run the `composer install` command from your command prompt.

    ```json
    {
        "require": {
        "gedcomx/gedcomx-php": "^1.1"
        }
    }
    ```
## (Proceed to [Step 3](https://github.com/FamilySearch/gedcomx-php/wiki/Tutorial) of the tutorial.)