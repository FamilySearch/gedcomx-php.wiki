# Step 4: Use the PHP SDK Documentation

To orient you on how to navigate the gedcomx-php SDK documentation, the following steps walk you through the methods used in the [tutorial.php](https://gist.github.com/fsdevsupport/e2771a43dfdf43d0f746) file to get the name of a person in the Family Tree.

1. Open the [gedcomx-php SDK documentation](http://familysearch.github.io/gedcomx-php/) documentation. 

2. Move to the  [Gedcomx\Extensions\FamilySearch\Rs\Client](http://familysearch.github.io/gedcomx-php/namespace-Gedcomx.Extensions.FamilySearch.Rs.Client.html) Namespace.

3. In the Classes Summary list, click the **FamilySearchClient** link to show the FamilySearchClient class details. Take a look at the following methods:

 * Familiarize yourself with the content of the ***_construct*** array method by clicking the associated links.
  This is where you put your app key, a redirect URI, and access token. For an example, see the $clientOptions array in the Setup section of the [tutorial.php](https://gist.github.com/fsdevsupport/e2771a43dfdf43d0f746) file.

 * Examine the **getOAuth2AuthorizationURI()** method to familiarize yourself with its parameters and return value. This method directs the user to the FamilySearch login page and returns an authorization code. 

 * Examine the **authenticateViaOAuth2AuthCode($code)** method and the **getAccessToken()** getter method to familiarize yourself with how to obtain authentication. This is how to get an authenticated access token.

4. Click the link in the left side of the **familytree()** Methods summary to open the page for the **FamilyTreeCollectionState** class. When you use the familytree() method it transitions you to the FamilyTreeCollectionState class state. 

5. Click the link in the left side of the **readPersonById()** Methods summary to open the **FamilyTreePersonState** class page.

6. See the "Methods inherited from Gedcomx\Rs\Client\PersonState" heading toward the bottom of the page and click the **getPerson()** link to see the **PersonState** class and its methods. The FamilyTreePersonState class inherits the getPerson() method from the PersonState class. 

7. Click the link in the left side of the **getPerson()** Methods summary to see the **Person** class. 

8. Click the link in the left side of the **getDisplayExtension()** Methods summary to see the **DisplayProperties** class.

    **The DisplayProperties class is where you can get (or set) a person's information.**

9. The **getName()** method getter is used to get the person's name.

## What Next?
You might want to [examine](https://github.com/FamilySearch/gedcomx-php-sample-app) or [run](http://gedcomx-php-sample-app.herokuapp.com/) the sample app as your next step, or simply get started coding on your own.
