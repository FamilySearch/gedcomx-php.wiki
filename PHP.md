# Read People with the FamilySearch PHP SDK

This document applies to web apps that use PHP to connect to the FamilySearch API. Explanations are provided for the following types of person read APIs, and suggestions are given on which to use:

 - Read current user
 - Read person ID (PID)
 - Read person with relationships

## Prerequisites

* Register as a FamilySearch Developer to obtain sandbox access. See step 1 of the [Getting Started Guide Overview](https://familysearch.org/developers/docs/guides/getting-started).
* Register an app to obtain an app key. See step 2 of the [Getting Started Guide Overview](https://familysearch.org/developers/docs/guides/getting-started).
* Be familiar with the PHP language and tools.
* Have PHP installed and configured on your local development environment.
  * Install PHP (version 5.4 or greater). 
      * Windows: Use [WampServer](http://www.wampserver.com/en/), [XAMPP](https://www.apachefriends.org/index.html), or [Manual Install](http://php.net/downloads.php).
      * Mac OS X: PHP should be pre-installed.
      * Linux: Use your package manager or build from source.
  * Install Composer. On [Linux/Unix/OSX](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx) install globally. On [Windows](https://getcomposer.org/doc/00-intro.md#installation-windows) follow the instructions.
* Install [Git](http://git-scm.com/downloads) for your platform (Mac OS, Windows, or Linux). 
  Git is needed during the library installation.
  **Note:** Mac developers might need to install the Xcode developer tools as part of this process.
  <br>You can verify that PHP, Composer, and Git are installed using the following commands in a command prompt window:
  - `php -v`
  - `composer --version`
  - `git --version`

## The FamilySearch PHP SDK

FamilySearch has developed a Software Development Kit (SDK) to help you connect your PHP app with the FamilySearch API. The FamilySearch API utilizes the GEDCOM X RS specification. This specification has been implemented in the gedcomx-php library, which also includes the FamilySearch PHP SDK.

You can view more information about the gedcomx-php library here:

* [Github Project](https://github.com/familysearch/gedcomx-php)
* [Documentation](https://familysearch.github.io/gedcomx-php/)

### Project Setup

**Important!** This document assumes you have a project directory in which you can place the sample code found below. This could be an existing PHP project, or you can create a new project by simply creating an empty directory in a location of your choice.

###Library Installation

The gedcomx-php library uses [Composer](https://getcomposer.org) to manage dependencies. To install the gedcomx-php library, from your project root directory on a console command line, run the following command:

```
composer require gedcomx/gedcomx-php
```

You need to `require` the Composer autoloader in order to make use of the Composer installed libraries. Our sample code already contains the following line for this purpose:

```php
require 'vendor/autoload.php';
```

## Usage
 * Read a **specific person ID** person details
 * Read the **current user** person details
 * Read the **person relationships** for a specific person ID

### Read Specific Person ID (PID)

When you read a person using a PID, you receive the following information:

 - Links to the following information:
    - "ancestry" 
    - "artifacts" 
    - "change-history" 
    - "child-relationships" 
    - "children" 
    - "collection" 
    - "descendancy" 
    - "discussion-references" 
    - "evidence-references" 
    - "matches" 
    - "merge" 
    - "non-matches" 
    - "notes" 
    - "parent-relationships" 
    - "parents" 
    - "person-with-relationships" 
    - "person" 
    - "portrait" 
    - "portraits" 
    - "source-descriptions" 
    - "source-references" 
    - "spouse-relationships" 
    - "spouses"
 - Living status
 - Gender
 - Name
 - Conclusion information
 - Source information

The information your read is cached in local memory so that you can potentially increase the performance of your app. See Caching Performance Programming, to consider how caching can increase perfomance.

You should read by PID when ever you need information other than relationships about a person.

####Sample Code—Read PID

Copy and paste the following sample code into a file you create named `read-pid.php` in your PHP project directory. 

```
<?php
require 'vendor/autoload.php';
session_start();
use Gedcomx\Extensions\FamilySearch\Rs\Client\FamilyTree\FamilyTreeStateFactory;
use Gedcomx\Rs\Client\PersonState;
use Gedcomx\Conclusion\Person;

$personId = "KW4V-6T4"; // John Hannon

if(isset($_SESSION['fs_access_token'])){
  $accessToken = $_SESSION['fs_access_token'];
  
  $stateFactory = new FamilyTreeStateFactory();
  $personState = $stateFactory
    ->newCollectionState("https://sandbox.familysearch.org/platform/collections/tree") //read the collection
      ->authenticateWithAccessToken($accessToken) //set the Access Token
      ->readPersonById($personId); //read the person
  $person = $personState->getPerson();
  // print_r($person);
}else{
  echo "Error: No access token";
  exit;
} 
?>
<html>
  <head>
    <title>Read a Person with PHP</title>
  </head>
  <body>
    <table>
      <tr>
        <th>Field</th>
        <th>Value</th>
      </tr>
      <tr>
        <td>Full Name:</td>
        <td><?= $person->getDisplayExtension()->getName(); ?></td>
      </tr>
      <tr>
        <td>Birth Date:</td>
        <td><?= $person->getDisplayExtension()->getBirthDate(); ?></td>
      </tr>
      <tr>
        <td>Death Date:</td>
        <td><?= $person->getDisplayExtension()->getDeathDate(); ?></td>
      </tr>
    </table>
  </body>
</html>
```

You can leave the default person ID provided in line 8, or get a person ID from your sandbox by logging in to [the FamilySearch sandbox](https://sandbox.familysearch.org/tree) and viewing the person information of a person in your tree. Place the person ID of the person you want to read into line 8 as the value of `$personId`

The person information should display when you visit the page at [http://localhost:5000/read-pid.php](http://localhost:5000/read-pid.php)

### Read Current User
When you read the current user, you get the information about the person who is currently logged in to FamilySearch. The information returned is the same detail as the information returned when you read a specific PID.

Use the <getCurrent> PHP SDK function call to read the current user.

#### Sample Code—Read Current User



### Read Person Relationships


#### Sample Code—Read Person Relationships

Copy and paste the following sample code into a file you create named `familysearch-readPID-relationships.php` in your PHP project directory.

```
<?php
require 'vendor/autoload.php';
use Gedcomx\Rs\Client\StateFactory;
use Gedcomx\Rs\Client\Rel;
use Guzzle\Http\Message\Request;

// Your app key goes here
define("CLIENT_ID",       "your-app-key-goes-here"); 

// The REDIRECT_URI should point to this PHP file. The redirect URI must be registered with your app key.
define("REDIRECT_URI",    "http://localhost:5000/familysearch-auth.php"); 

// This configuration uses the Sandbox system.
define("TREE_DISCOVERY",   "https://sandbox.familysearch.org/platform/collections/tree");

if (!isset($_GET['code'])) {
  // Check to make sure the CLIENT_ID has been configured above (Line 8).
  if (CLIENT_ID == "your-app-key-goes-here") {
    echo <<<HTML
      <html><body><p>Your sample code isn't configured yet. Please do the following: <ul><li>If you have not yet obtained an app key, register for an app key <a href="https://familysearchcommunity.force.com/Developer/FSDev_CommunitiesCustomLogin?startURL=%2FFSDev_MyDevHomePage">here</a>.</li><li>Copy and paste your app key in the configuration for the CLIENT_ID constant (line 8 of familysearch-auth.php).</li><li>Add the following Redirect URI to your app configuration: http://localhost:5000/familysearch-auth.php</li></ul></body></html>
HTML;
    
  } else {
    // Step 1: Read the current user
    $authURI = getCurrentURI(REDIRECT_URI);
    redirectTo($authURI);    
  }

} else {
  // Currently responding to request at http://localhost:5000/familysearch-auth.php?code=54-56-LONG-CODE-75
  // Step 2: 
  // Success!
    echo <<<HTML
<html><body><p>Congratulations! You have an access token: {$accessToken} </p><p>This is saved in \$_SESSION['fs_access_token'].</p><p>Now, create your read-person.php file.</p><p>After you have updated it, visit your <a href="read-person.php">read-person.php</a>.</p></body></html>
HTML;
    exit;
}

/**
 * Send the Location header to the browser with the 
 * appropriate status code to redirect the user's browser.
 */
function redirectTo($url,$status = 302)
{
  header('Location: '.$url, true, $status);
  exit;
}

/**
 * Builds the URI to which you will send your user.
 *
 * @param: $clientId - this is the app key associated with your app
 * @param: $redirectURL - for this example, it should be set to the location of this file
 */
function getAuthorizationURI($clientId, $redirectURL)
{
  $stateFactory = new StateFactory();
  // Read system configuration information to discover the Authorization URI location.
  $treeState = $stateFactory
    ->newCollectionState(TREE_DISCOVERY);
  
  // Pull the Authorization URI out of the discovery document.
  $authorizeURI = $treeState->getLink(Rel::OAUTH2_AUTHORIZE)->getHref();
  
  // Get the Guzzle client for the purpose of constructing a URI.
  $request = $treeState->getClient()->createRequest(Request::GET, $authorizeURI);
  
  // Add query parameters to the URI. This will automatically escape the parameter values correctly.
    $query = $request->getQuery();
    $query->add('response_type', 'code');
    $query->add('client_id', $clientId);
    $query->add('redirect_uri', $redirectURL);
  
  // return the complete URI
  return $request->getUrl();
}

/**
 * Exchange the authorization code for an access token.
 * 
 * @param: $authCode - this is the `code` parameter passed to your redirect URI. 
 * @param: $clientId - this is the app key associated with your app
 * @param: $redirectURL - for this example, it should be set to the location of this file
 */
function getAccessToken($authCode,$clientId,$redirectURL)
{
  $stateFactory = new StateFactory();
  
  // Read system configuration information to discover the Token endpoint.
  $treeState = $stateFactory
    ->newCollectionState(TREE_DISCOVERY);
  
  // Make the request to exchange authorization code for access token.
  return $treeState->authenticateViaOAuth2AuthCode($authCode,$redirectURL,$clientId)->getAccessToken();
}

?>
```

#### Configure the Code

**Important!** Your sample code must be configured.

* Login to the [FamilySearch developer site](https://familysearchcommunity.force.com/Developer/FSDev_CommunitiesCustomLogin?startURL=%2FFSDev_MyDevHomePage), and add `http://localhost:5000/familysearch-auth.php` as a Redirect URI to your registered FamilySearch app.
* Copy and paste your app key as the value of the CLIENT_ID constant (line 8 of familysearch-auth.php).

#### Start the Web Server

To serve the code in this file, start the [PHP built-in web server](http://php.net/manual/en/features.commandline.webserver.php) by running the following command on a command line from the root directory of your project:

```
php -S localhost:5000
```

#### Test the Code

To test the code you just created, visit the page at [http://localhost:5000/familysearch-auth.php](http://localhost:5000/familysearch-auth.php)

You should be directed to a sign in page. Sign in with your sandbox user name and password.

The app obtains an access token which is saved in a session variable named `$_SESSION['fs_access_token']` 
