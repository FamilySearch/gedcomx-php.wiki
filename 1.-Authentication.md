The purpose of this document is to help you get started using the gedcomx-php library to interact with the FamilySearch API. We will step through the authentication process, and obtain a FamilySearch API access token.

### Prerequisites
* [Register as a FamilySearch Developer](https://familysearchcommunity.force.com/Developer/FSDev_DevRegistration) to obtain sandbox access.
* [Register an app](https://familysearchcommunity.force.com/Developer/FSDev_MyApp_Creation) to obtain an app key.
  * *You may enter the callback URL for your app when you register your app. The callback URL is the web-accessible URL to the project you will create. If you do not know the project URL now, it will be revisited later in this document. If you know the project URL, the callback URL format is `http://YOURPROJECTURL/familysearch-auth.php`*

Your work environment must include the following applications:
* [PHP 5.4+](http://php.net/manual/en/install.php) (The language of this SDK)
  * *You can also use pre-build environments like [WAMP Server](http://www.wampserver.com/) (Windows), [XAMPP](https://www.apachefriends.org/) (Windows), [MAMP](https://www.mamp.info/) (OS X), or [Vagrant](http://vagrantup.com/) (Any OS).*

* [Git](http://git-scm.com/downloads) (Versioning system for coding)
* [Composer](https://getcomposer.org/doc/00-intro.md) (PHP Packages Manager)

**Note:** Mac developers might need to install the Xcode developer tools as part of this process.

You can verify that each of the required applications is installed by running the following code one line at a time, at your command line or command prompt:
```
php -v
composer --version
git --version
```

## Project Setup
First, choose a location for your project. This location can be any directory on your computer. You simply need to know where it is. 

For the greatest ease, your project should be accessible through a web server. The web server you use should allow browser access to your files at URL http://localhost. If you do not have a web server to use, the examples below can use PHP as its own web server for testing purposes.

Next, place the [example files](https://gist.github.com/fsdevsupport/d4a176d001e72e9b1dee) in your project directory. At this point, you should have file `familysearch-auth.php` in your project directory. 

## Register Your Callback URL
Specify in your FamilySearch app at [My Apps](https://familysearchcommunity.force.com/Developer/FSDev_MyAppsListPage), the callback URL. The callback URL is the path to your project files that FamilySearch sends information to after processing a request. 

  * If you know the callback URL, then update your app with that URL. 
  * If you do **not** know your callback URL, you can have PHP run its own self-embedded server and use the following URL:
`http://localhost:5000/familysearch-auth.php`

### Modify the Sample Code
You need to make two small changes to the sample code in file `familysearch-auth.php`. 
* [On line 8](https://gist.github.com/dovy/eccab2dcc60e2d4572bc#file-familysearch-auth-php-L8) you must provide your `CLIENT_ID`, which is your [app key](https://familysearchcommunity.force.com/Developer/FSDev_MyAppsListPage).
* [On line 11](https://gist.github.com/dovy/eccab2dcc60e2d4572bc#file-familysearch-auth-php-L11) you must specify your `REDIRECT_URI`, which is your callback URL.

### Install Code Dependencies

  * Install the SDK and its dependencies. This must be done only one time for each project you create. Run the following command at your command prompt.  
`composer require gedcomx/gedcomx-php`
  * If you are not using your own web server, start the self-embedded server using the following command at the command prompt from your project directory:  
`php -S localhost:5000`  
Your project is now running at `http://localhost:5000/`.

## Try Out Your Project
Visit the authorization page in your project (at [http://localhost:5000/familysearch-auth.php](http://localhost:5000/familysearch-auth.php) if you are using the embedded server). You will be directed to FamilySearch to authenticate your sandbox user. On success, you will have a session access code which is your authentication.

# Congratulations!
You just interacted with the FamilySearch API by using the PHP SDK to obtain authentication.