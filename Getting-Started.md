The purpose of this document is to help you get started using the gedcomx-php library and interacting with the FamilySearch API. We will step through the basic authentication process as well as perform a basic person read using the FamilySearch API.

### Prerequisites
* [Register as a FamilySearch Developer](https://familysearchcommunity.force.com/Developer/FSDev_DevRegistration) to obtain sandbox access.
* [Register an app](https://familysearchcommunity.force.com/Developer/FSDev_MyApp_Creation) to obtain an app key.
  * *You may enter your callback URL at registration. This will be the web-accessible URL to the project you will create. If you don't know that now, it will be revisited later in this documentation. If you know it, the callback url will be as follows: `http://YOURURL/familysearch-auth.php`*

In addition, you need an environment to work with. This environment requires the following: PHP 5.4+
* [PHP 5.4+](http://php.net/manual/en/install.php) (Language of this SDK)
  * *You may also use pre-build environments like [WAMP Server](http://www.wampserver.com/) (Windows), [XAMPP](https://www.apachefriends.org/) (Windows), [MAMP](https://www.mamp.info/) (OS X), or [Vagrant](http://vagrantup.com/) (Any OS).*

* [Git](http://git-scm.com/downloads) (Versioning system for coding)
* [Composer](https://getcomposer.org/doc/00-intro.md) (PHP Packages Manager)

*Note: Mac developers might need to install the Xcode developer tools as part of this process.*

Once your environment is setup, you can verify that each of the required applications are installed by running this code (one line at a time) in your command line or command prompt.
```sh
php -v
composer --version
git --version
```



## Project Setup
First, choose a location for your project. This can be any directory on your computer. You simply need to know where it is. For the greatest ease, it should also be accessible via your browser. Usually this would exist on http://localhost. If, however, you cannot figure that out, we will give you an example below where you can run PHP as its own server.

First, let's grab the example files. You can see them here or download a zip. https://gist.github.com/dovy/eccab2dcc60e2d4572bc  In the end you should have two files in your project directory. `familysearch-auth.php` and 'read-person.php'

### Installing Code Dependencies
With the sample files in place, you're ready to install the SDK and its dependencies. Run the following command in your command prompt.
```
composer require gedcomx/gedcomx-php
```

## Register Callback URL
With your app created, you need to specify a callback URL. This is the URL that FamilySearch sends information to as soon as an user authenticates their account. Return to 

This is the path to your files being served by the web. If you have that, then it's easy. If you can't figure it out, you can also have PHP run it's own self-embedded server. To initiate it is simply typing this code within the directory your project resides: `php -S localhost:5000`. Your project is now running at: http://localhost:5000/.

Whatever you base URL may be, you need to add the callback URL to the app. It should look as follows: 
```
http://localhost:5000/familysearch-auth.php
```
If you used a different url, then replace `http://localhost:5000/` with whatever is appropriate.

### Final Setup - Modify the Sample Code
Now we must make two small changes to the sample code. Edit `familysearch-auth.php`. 
* [On line 8](https://gist.github.com/dovy/eccab2dcc60e2d4572bc#file-familysearch-auth-php-L8) you must provide your `CLIENT_ID`, or your [APP key](https://familysearchcommunity.force.com/Developer/FSDev_MyAppsListPage).
* [On line 10](https://gist.github.com/dovy/eccab2dcc60e2d4572bc#file-familysearch-auth-php-L11) you must specify your `REDIRECT_URI`, or callback URL.

## Try Out Your Project
You can now visit your project! The first page you will want to visit in your browser is `familysearch-auth.php`. You will be redirected to FamilySearch to authenticate your sandbox user. On success, the page will instruct you (on success) to visit `read-person.php`.

# Congratulations
You have just interacted with the FamilySearch API from PHP.