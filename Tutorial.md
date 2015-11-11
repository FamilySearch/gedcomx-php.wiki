# Step 3: Build the tutorial.php App

**NOTE:** You must complete the previous steps of the tutorial before proceeding.

This tutorial app will get you started with the FamilySearch gedcomx-php SDK.

To complete the tutorial you will need to alternate between editing the tutorial.php file and running it in your browser.

## Create and run tutorial.php
1. Copy the following code into a text file using your editor.
  ```  
  <html><body>
    <head>
      <title>PHP Tutorial: FamilySearch PHP SDK</title>
    </head>
    <h1>Welcome to the Tutorial for the Gedcom X PHP SDK</h1>
  
    <?php
      // *** SETUP ***************************************************
  
      // *** AUTHENTICATE  *******************************************
  
      // *** READ CURRENT USER ***************************************
  
      // *** SEARCH **************************************************
  
      // *** READ PID ************************************************
  
      // =================== FUNCTIONS =======================
      function printPerson($person){
  
      if(!$person) return;
      $personId = $person->getId();
      $displayInfo = $person->getDisplayExtension();
    ?>

    <h3><?= $displayInfo->getName(); ?></h3>
      <div class="panel panel-default">
        <table class="table">
          <tr>
            <th>ID</th>
            <th>  Gender</th>
            <th>  Birth Date</th>
            <th>  Status</th>
          </tr>
          <tr>
            <td><?= $personId; ?></td>
            <td><?= $displayInfo->getGender(); ?></td>
            <td><?= $displayInfo->getBirthDate(); ?></td>
            <td><?= $person->isLiving() ? 'Living' : 'Deceased'; ?></td>
          </tr>
        </table>
      </div>

    <?php
      } // **END OF printPerson FUNCTION**	
    ?>

  </body></html>
  ```
2. Name the file tutorial.php and save it in your project folder.
3. From a browser, run the tutorial.php app using the following URL:

  [[http://localhost:5000/tutorial.php]]

## Authenticate with FamilySearch
Your app must first authenticate a user with FamilySearch. 
To authenticate you must use an app key that is assigned to your app by FamilySearch.
This app key is used to obtain an access token which is required by each FamilySearch API endpoint.

1. Insert the following AUTHENTICATION CODE into the tutorial.php file.

  ```
  require '/vendor/autoload.php';
  use Gedcomx\Extensions\FamilySearch\Rs\Client\FamilySearchClient;

  // INITIALIZE A PHP SESSION
  session_start();
  $clientOptions = array(
    'environment' => 'sandbox',
  // LOAD YOUR APP KEY (You can find your app key in "My Apps" on the FamilySearch developer site)
    'clientId' => 'YOURAPPKEYGOESHERE',
    'redirectURI' => 'http://localhost:5000/tutorial.php'
    );

  if(isset($_SESSION['fs_access_token'])){
    $clientOptions['accessToken'] = $_SESSION['fs_access_token'];
  }
    // INSTANTIATE A CLIENT
  $client = new FamilySearchClient($clientOptions);

  ```

2. Find your app key in the FamilySearch Developer website on the [My Apps](https://grms.force.com/Developer/FSDev_MyAppsListPage) page.
3. Copy your app key into the designated line of the AUTHENTICATION CODE.
4. Save tutorial.php and refresh the page that is running it in your browser.

## Get the Current User
With your access token you can now use any of the methods in the PHP SDK.
Start by reading the current user in the FamilySearch Tree.

1. Insert the following code at CURRENT USER in the tutorial.php file.

<pre><code>


</code></pre>

2. Save tutorial.php and refresh the page that is running it in your browser.

## Search for People in the Tree
You can specify search criteria to perform a search of people in the tree.
 
1. Insert the following code at SEARCH in the tutorial.php file.

<pre><code>


</code></pre>
2. Save tutorial.php and refresh the page that is running it in your browser.
3. Perform a few searches to demonstrate the search capability.

## Read a Tree Person by Person ID
If you know a person ID (PID) of someone in the Tree you can read the details of that person.
 
1. Insert the following code at READ BY PERSON ID in the tutorial.php file.

<pre><code>


</code></pre>

2. Save tutorial.php and refresh the page that is running it in your browser.
3. Use a PID from your search to read that person by PID.

## (Proceed to [Step 4](https://github.com/FamilySearch/gedcomx-php/wiki/Using-the-SDK-Documentation) of the tutorial if Desired.)