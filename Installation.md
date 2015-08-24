#Installing the gedcomx-php SDK

## Prerequisites

Prior to installing the gedcomx-php SDK you must install the following components.

* [PHP 5.4+](http://php.net/manual/en/install.php) (The language of this SDK)
  * *You can install PHP using pre-built environments such as [WAMP Server](http://www.wampserver.com/) (Windows), [XAMPP](https://www.apachefriends.org/) (Windows), [MAMP](https://www.mamp.info/) (OS X), or [Vagrant](http://vagrantup.com/) (Any OS).*

* [Git](http://git-scm.com/downloads) (Versioning system for coding)
* [Composer](https://getcomposer.org/doc/00-intro.md) (PHP Packages Manager)

**Note:** Mac developers might need to install the Xcode developer tools as part of this process.

You can verify that each of the required components is installed by running the following commands one line at a time, at your command line or command prompt:
```
php -v
composer --version
git --version
```

## Installation Steps

The gedcomx-php SDK uses [composer](https://getcomposer.org) to manage dependencies. These instructions assume that you have installed [Composer globally](https://getcomposer.org/doc/00-intro.md#globally).

**NOTE:** You only need to install the PHP SDK one time for each PHP project you set up. 

* To activate Composer and install the GedcomX PHP SDK library, run the following command from the root of your project:

    ```
    composer require gedcomx/gedcomx-php
    ```

* Alternatively, you can add the following configuration to an existing composer.json file then run the `composer install` command from your command prompt.

    ```json
    {
        "require": {
        "gedcomx/gedcomx-php": "^1.1"
        }
    }
    ```
