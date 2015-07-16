The purpose of this document is to help you set up a PHP project so you can develop PHP code that calls FamilySearch resources using the GedcomX PHP SDK.

##Initial Setup
You must complete the following steps:
 
* If you do not already have access to the FamilySearch sandbox, [Register as a FamilySearch Developer](https://familysearchcommunity.force.com/Developer/FSDev_DevRegistration) to obtain sandbox access.

* You must have installed [PHP 5.4+](http://php.net/manual/en/install.php) (The language of this SDK)
  * *You can install PHP using pre-built environments such as [WAMP Server](http://www.wampserver.com/) (Windows), [XAMPP](https://www.apachefriends.org/) (Windows), [MAMP](https://www.mamp.info/) (OS X), or [Vagrant](http://vagrantup.com/) (Any OS).*

* You must have installed [Git](http://git-scm.com/downloads) (Versioning system for coding)
* You must have installed [Composer](https://getcomposer.org/doc/00-intro.md) (PHP Packages Manager)

**Note:** Mac developers might need to install the Xcode developer tools as part of this process.

You can verify that each of the required applications is installed by running the following code one line at a time, at your command line or command prompt:
```
php -v
composer --version
git --version
```

##Project Setup
Choose a location for your project. This location can be any directory on your computer. You simply need to know where it is. For greatest ease, your project should be accessible through a web server. The web server you use should allow browser access to your files at URL http://localhost. If you do not have a web server to use, the examples below can use PHP as its own web server for testing purposes.

Next, place the [example files]() in your project directory. At this point, you should have file `helloFamilySearch.php` in your project directory. 

## Register Your Callback URL
Login to the FamilySearch developer site and go to [My Apps](https://grms.force.com/Developer/FSDev_MyAppsListPage). Create an app to obtain an app key. You will need to add a callback URL. The callback URL is the web-accessible URL to your PHP project files. 
 * If you know the project URL, the callback URL format is `http://YOURPROJECTURL/familysearch-auth.php`
 * If you do **not** know your callback URL, you can have PHP run its own self-embedded server and use the following URL:
`http://localhost:5000/familysearch-auth.php`

**NOTE:** Be sure to Save after you Add the URL.
