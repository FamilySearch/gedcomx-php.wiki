Follow these instructions to register yourself with FamilySearch as a partner developer, and to register your app with FamilySearch.

## Partner Registration
* If you do not already have access to the FamilySearch sandbox, [Register as a FamilySearch Developer](https://grms.force.com/Developer/FSDev_DevRegistration) to obtain a partner account. You will be given a user name and password to access the FamilySearch sandbox.

## App Registration
You must register your app and assign it a redirect URI. When your app is registered an app key is assigned to it.

Go to [My Apps](https://grms.force.com/Developer/FSDev_MyAppsListPage) on the FamilySearch Developer site. Create an app and add a redirect URI. The redirect URI is your web-accessible project URI.
 * If you know your project URI, the format for the redirect URI is `http://YOURPROJECTURI/YOURAPPNAME.php`
 * If you do **not** know your project URI, you can have PHP run its own self-embedded server and use the following redirect URI:
`http://localhost:5000/YOURAPPNAME.php`

**NOTE:** Be sure to Save after you Add the redirect URI.
