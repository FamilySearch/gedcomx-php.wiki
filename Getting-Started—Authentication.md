The purpose of this document is to help you get started using the gedcomx-php library and interacting with the FamilySearch API. We will step through the basic authentication process as well as perform a basic person read using the FamilySearch API.

### Prerequisites
* [Register as a FamilySearch Developer](https://familysearchcommunity.force.com/Developer/FSDev_DevRegistration) to obtain sandbox access.
* [Register an app](https://familysearchcommunity.force.com/Developer/FSDev_MyApp_Creation) to obtain an app key.
  * *You may enter your callback URL at registration. This is the web-accessible URL to the project you will create. If you don't know the project URL now, it will be revisited later in this documentation. If you know the project URL, the callback URL is `http://YOURURL/familysearch-auth.php`*

You also need an environment to work with that includes the following: PHP 5.4+
* [PHP 5.4+](http://php.net/manual/en/install.php) (Language of this SDK)
  * *You may also use pre-build environments like [WAMP Server](http://www.wampserver.com/) (Windows), [XAMPP](https://www.apachefriends.org/) (Windows), [MAMP](https://www.mamp.info/) (OS X), or [Vagrant](http://vagrantup.com/) (Any OS).*

* [Git](http://git-scm.com/downloads) (Versioning system for coding)
* [Composer](https://getcomposer.org/doc/00-intro.md) (PHP Packages Manager)

*Note:* Mac developers might need to install the Xcode developer tools as part of this process.

With your environment is setup, you can verify that each of the required applications is installed by running this code (one line at a time) on your command line or command prompt.
```sh
php -v
composer --version
git --version
```



## Project Setup
First, choose a location for your project. This location can be any directory on your computer. You simply need to know where it is. For the greatest ease, it should also be accessible through your browser. Usually this exists on http://localhost. If you cannot figure that out right now, we include an example below where you can run PHP as its own server instead.

Next, grab the example files. You can see them or download a zip at https://gist.github.com/dovy/eccab2dcc60e2d4572bc  At this point, you should have two files in your project directory. `familysearch-auth.php` and 'read-person.php'

### Installing Code Dependencies
With the sample files in place, install the SDK and its dependencies. Run the following command at your command prompt.
```
composer require gedcomx/gedcomx-php
```

## Register Your Callback URL
You need to specify a callback URL, in the app you created in FamilySearch. The callback URL is the path to your project files that FamilySearch sends information to after processing a request, such as a request for authentication. 

If you have the callback URL, then update your app with that URL. If you do not know your callback URL, you can have PHP run its own self-embedded server. To start the self-embedded server, run the following command at the command prompt from your project directory: `php -S localhost:5000`. Your project is now running at: http://localhost:5000/.

If you are running the self-embedded server, the callback URL should look as follows: 
```
http://localhost:5000/familysearch-auth.php
```
If you use a different URL, then replace `http://localhost:5000/` with the appropriate URL.

### Final Setup - Modify the Sample Code
You need to make two small changes to the sample code. Edit `familysearch-auth.php`. 
* [On line 8](https://gist.github.com/dovy/eccab2dcc60e2d4572bc#file-familysearch-auth-php-L8) you must provide your `CLIENT_ID`, which is your [APP key](https://familysearchcommunity.force.com/Developer/FSDev_MyAppsListPage).
* [On line 11](https://gist.github.com/dovy/eccab2dcc60e2d4572bc#file-familysearch-auth-php-L11) you must specify your `REDIRECT_URI`, which is your callback URL.

## Try Out Your Project
You can now visit your project to see if it works! The first page to visit in your browser is `familysearch-auth.php`. You will be directed to FamilySearch to authenticate your sandbox user. On success, the page will instruct you to visit `read-person.php`.

# Congratulations
You have just obtained FamilySearch authentication and interacted with the FamilySearch API by using the PHP SDK.