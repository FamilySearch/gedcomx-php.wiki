This tutorial will get you started with using the FamilySearch gedcomx-php SDK.
Start here and complete each section of this document in sequence.

It is required that you complete the prerequisites outlined in previous steps before proceeding with this tutorial.

##Set Up a Project

* Create a new folder for your PHP project. This folder can be located anywhere on your computer. You simply need to know where it is. For greatest ease, your project should be accessible through a web server. The web server you use should allow browser access to your files at URL http://localhost. If you do not have a web server to use, the tutorial app can be run using the internal PHP web server.

* Download the tutorial.php [gist file](https://gist.github.com/marshalldan/19a513a42361c6ec2b0f) and put a copy in your project folder.

* Create a tutorial.php text file in your project folder and copy the entire content of the [tutorial app](https://github.com/FamilySearch/gedcomx-php/wiki/PHP-SDK-Tutorial-App) file into it. At this point, you should have file `tutorial.php` in your project directory.

## Start PHP

Open a console, move to your PHP project folder, and start the PHP server using the following command:
```
php -S localhost:5000
```
## Run tutorial.php
From a browser, run the tutorial.php app using the following URL:

[[http://localhost:5000/tutorial.php]]

## Edit tutorial.php as instructed.
Open your tutorial.php file in an editor in order to make changes as instructed throughout the tutorial.
You will need your app key for the first step of the tutorial. You can find your app key on the FamilySearch Developer website on the [My Apps](https://grms.force.com/Developer/FSDev_MyAppsListPage) page.

## Using the PHP SDK Documentation
To orient you on how to navigate the PHP SDK documentation, it would be helpful to walk you through the process of getting the name of a person in the Family Tree.

### Instantiating a Client
1. You must first populate a FamilySearchClient class array with an app key, a redirect URI, and an access token.
You can see the fields of the array in the FamilySearchClient class _construct method. To find this _construct, go to the Gedcomx\Extensions\FamilySearch\Rs\Client namespace. The FamilySearchClient class contains the _construct method along with other methods.

2. With the array populated you must use the PHP "new" command to create a FamilySearchClient class instance. This places you in the FamilySearchClient state. You must transition from one "class" state to another in order to initiate the methods that will give you the information you need.

     **Activity** View the FamilySearchClient class in the PHP SDK documentation to see the available methods. 

### Steps to Authenticate
1. Use the getOAuth2AuthorizationURI() method to ask the user to login. 

2. Use the authenticateViaOAuth2AuthCode($code)->getAccessToken() getter to retrieve the authorized access token.

### Steps to Get a Name

After authenticating with FamilySearch, the following steps will take you from state to state in order to obtain information about a person you have identified by person ID. In this case we will get the person's name.

**Activity:** Begin in the PHP SDK documentation with the FamilySearchClient state and follow the states listed in the following steps to locate the methods. As you go, notice some of the other methods that are available in the various states.

1. Use the familytree() method to transition to the FamilyTreeCollectionState.

2. Use the readPersonById() method to transition to the FamilyTreePersonState.  

3. The FamilyTreePersonState inherits the getPerson() method from the PersonState. Use the getPerson() method to transition to the Person state.

4. Use the getDisplayExtension() method to transition to the DisplayProperties state.

5. Retreive the person's name using the getName() getter.

## What Next?
You might want to examine the sample app as your next step, or simply get started coding on your own.
