The purpose of this document is to help you register yourself and your app with FamilySearch.

##Partner Registration
* If you do not already have access to the FamilySearch sandbox, [Register as a FamilySearch Developer](https://familysearchcommunity.force.com/Developer/FSDev_DevRegistration) to obtain sandbox access.

## Register Your App
Login to the FamilySearch developer site and go to [My Apps](https://grms.force.com/Developer/FSDev_MyAppsListPage). Create an app to obtain an app key. You will need to add a callback URL. The callback URL is the web-accessible URL to your PHP project files. 
 * If you know the project URL, the callback URL format is `http://YOURPROJECTURL/familysearch-auth.php`
 * If you do **not** know your callback URL, you can have PHP run its own self-embedded server and use the following URL:
`http://localhost:5000/familysearch-auth.php`

**NOTE:** Be sure to Save after you Add the URL.
