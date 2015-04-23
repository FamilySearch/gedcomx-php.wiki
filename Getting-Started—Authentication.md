The purpose of this document is to help you get started using the gedcomx-php library to interact with the FamilySearch API. We will step through the authentication process, and perform a person read using the FamilySearch API.

For details, see the [gedcomx-php documentation](http://familysearch.github.io/gedcomx-php/).

### Prerequisites
* [Register as a FamilySearch Developer](https://familysearchcommunity.force.com/Developer/FSDev_DevRegistration) to obtain sandbox access.
* [Register an app](https://familysearchcommunity.force.com/Developer/FSDev_MyApp_Creation) to obtain an app key.
  * *You may enter the callback URL for your app at registration. The callback URL is the web-accessible URL to the project you will create. If you do not know the project URL now, it will be revisited later in this document. If you know the project URL, the callback URL is `http://YOURPROJECTURL/familysearch-auth.php`*

Your work environment must include the following applications:
* [PHP 5.4+](http://php.net/manual/en/install.php) (The language of this SDK)
  * *You can also use pre-build environments like [WAMP Server](http://www.wampserver.com/) (Windows), [XAMPP](https://www.apachefriends.org/) (Windows), [MAMP](https://www.mamp.info/) (OS X), or [Vagrant](http://vagrantup.com/) (Any OS).*

* [Git](http://git-scm.com/downloads) (Versioning system for coding)
* [Composer](https://getcomposer.org/doc/00-intro.md) (PHP Packages Manager)

**Note:** Mac developers might need to install the Xcode developer tools as part of this process.

You can verify that each of the required applications is installed by running the following code one line at a time, at your command line or command prompt:
```sh
php -v
composer --version
git --version
```



## Project Setup
First, choose a location for your project. This location can be any directory on your computer. You simply need to know where it is. For the greatest ease, your project should be accessible through your browser. Browser access is usually at http://localhost. If you do not know your project URL, we give you an example below where you can run PHP as its own server instead.

Next, place the [example files](https://gist.github.com/fsdevsupport/d4a176d001e72e9b1dee) in your project directory. At this point, you should have two files in your project directory. `familysearch-auth.php` and `read-person.php`

## Register Your Callback URL
You need to specify the callback URL in the FamilySearch app you created. The callback URL is the path to your project files that FamilySearch sends information to after processing a request. 

If you have the callback URL, then update your app with that URL. If you do not know your callback URL, you can have PHP run its own self-embedded server. To start the self-embedded server, run the following command at the command prompt from your project directory: `php -S localhost:5000`. Your project is now running at http://localhost:5000/.

If you are running the self-embedded server, the callback URL should look as follows: 
```
http://localhost:5000/familysearch-auth.php
```
If you use a different URL, then replace `http://localhost:5000/` with the appropriate URL.

### Modify the Sample Code
You need to make two small changes to the sample code in file `familysearch-auth.php`. 
* [On line 8](https://gist.github.com/dovy/eccab2dcc60e2d4572bc#file-familysearch-auth-php-L8) you must provide your `CLIENT_ID`, which is your [app key](https://familysearchcommunity.force.com/Developer/FSDev_MyAppsListPage).
* [On line 11](https://gist.github.com/dovy/eccab2dcc60e2d4572bc#file-familysearch-auth-php-L11) you must specify your `REDIRECT_URI`, which is your callback URL.

Optionally in the `read-person.php` file, you can specify the person in the sandbox that you want to read. You can leave the default person ID provided in line 8, or get a person ID from your sandbox by logging in to [the FamilySearch sandbox](https://sandbox.familysearch.org/tree) and viewing the person information of a person in your tree. Place the person ID of the person you want to read into line 8 as the value of `$personId`.


### Install Code Dependencies
With the sample files in place, install the SDK and its dependencies. Run the following command at your command prompt.
```
composer require gedcomx/gedcomx-php
```


## Try Out Your Project
Visit your project to see if it works! The first page to visit in your browser is `familysearch-auth.php` (at [http://localhost:5000/familysearch-auth.php](http://localhost:5000/familysearch-auth.php) if you are using the embedded server). You will be directed to FamilySearch to authenticate your sandbox user. On success, the page will instruct you to visit `read-person.php` (at [http://localhost:5000/read-person.php](http://localhost:5000/read-person.php) if you are using the embedded server).

# Congratulations
You just interacted with the FamilySearch API by using the PHP SDK to obtain authentication, and read a person record.