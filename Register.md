Follow these instructions to register yourself with FamilySearch as a partner developer, and to register your app with FamilySearch.

##Partner Registration
* If you do not already have access to the FamilySearch sandbox, [Register as a FamilySearch Developer](https://grms.force.com/Developer/FSDev_DevRegistration) to obtain a partner account. You will be given a user name to access the FamilySearch sandbox.

## Register Your App
You must register your app and assign it a redirect URI. When your app is registered an app key is assigned to it.

Login to the FamilySearch developer site with your partner account and go to [My Apps](https://grms.force.com/Developer/FSDev_MyAppsListPage). Create an app and add a redirect URI. The redirect URI is the your web-accessible project URI.
 * If you know your project URI, the format for the redirect URI is `http://YOURPROJECTURI/YOURAPPNAME.php`
 * If you do **not** know your project URI, you can have PHP run its own self-embedded server and use the following redirect URI:
`http://localhost:5000/YOURAPPNAME.php`

**NOTE:** Be sure to Save after you Add the redirect URI.
