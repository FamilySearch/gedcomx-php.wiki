The purpose of this document is to step you through the authentication process, and obtain a FamilySearch API access token using the Gedcom X PHP SDK.

### Prerequisites
### Modify the Sample Code
You need to make two small changes to the sample code in file `familysearch-auth.php`. 
* [On line 8](https://gist.github.com/fsdevsupport/d4a176d001e72e9b1dee#file-familysearch-auth-php-L8) and line 19 you must put your `CLIENT_ID`, which is your [app key](https://familysearchcommunity.force.com/Developer/FSDev_MyAppsListPage).
* [On line 11](https://gist.github.com/fsdevsupport/d4a176d001e72e9b1dee#file-familysearch-auth-php-L11) you must specify your `REDIRECT_URI`, which is your callback URL.

### Install Code Dependencies

  * Install the SDK and its dependencies. This needs to be done only one time for each project you create. From the directory that contains your source code, run the following command at your command prompt:  
`composer require gedcomx/gedcomx-php`
  * If you are not using your own web server, start the self-embedded server using the following command at the command prompt from your project directory:  
`php -S localhost:5000`  
Your project is now running at `http://localhost:5000/`.

## Try Out Your Project
In a browser, visit the authorization page in your project (at [http://localhost:5000/familysearch-auth.php](http://localhost:5000/familysearch-auth.php) if you are using the embedded server). You will be directed to FamilySearch to authenticate your sandbox user. On success, you will have a session access token which is your authentication.

# Congratulations!
You just interacted with the FamilySearch API by using the PHP SDK to obtain authentication.