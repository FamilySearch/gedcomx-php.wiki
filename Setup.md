The purpose of this document is to help you set up a PHP project so you can develop PHP code that calls FamilySearch resources using the GEDCOM X PHP SDK.

##Project Setup

* Choose a location for your project. This location can be any directory on your computer. You simply need to know where it is. For greatest ease, your project should be accessible through a web server. The web server you use should allow browser access to your files at URL http://localhost. If you do not have a web server to use, the examples below can use PHP as its own web server for testing purposes.

* Place the [example files]() in your project directory. At this point, you should have file `helloFS.php` in your project directory.

## Register Your Callback URL
Login to the FamilySearch developer site and go to [My Apps](https://grms.force.com/Developer/FSDev_MyAppsListPage). Create an app to obtain an app key. You will need to add a callback URL. The callback URL is the web-accessible URL to your PHP project files. 
 * If you know the project URL, the callback URL format is `http://YOURPROJECTURL/HelloFS.php`
 * If you do **not** know your callback URL, you can have PHP run its own self-embedded server and use the following URL:
`http://localhost:5000/HelloFS.php`

**NOTE:** Be sure to Save after you Add the URL.
