# Read People with the FamilySearch PHP SDK

This document applies to web apps that use PHP to connect to the FamilySearch API. Explanations are provided for the following types of person read APIs, and suggestions are given on which to use:

 - Read person ID (PID)
 - Read current user
 - Read person with relationships

## Prerequisites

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
git --version
composer --version
```
### Setup

#### Create a Project

Place the example files in a project directory. You can see the example files or download a zip at https://gist.github.com/dovy/eccab2dcc60e2d4572bc. At this point, you should have the following files in your project directory: 

```sh
familysearch-auth.php
read-pid.php
read-user.php
read-relationships.php
```
#### Register Callback URLs
For each file in your project, register a redirect URI in the FamilySearch app you are using for this project.
Go to [My Apps](https://familysearchcommunity.force.com/Developer/FSDev_MyAppsListPage) on the FamilySearch partner developer site.

## Usage
 * **Specific person ID** person details
 * **Current user** person details
 * **Person relationships** for a specific person ID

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

The information your read is cached in local memory so that you can potentially increase the performance of your app. See the [Caching guide](https://familysearch.org/developers/docs/guides/caching), to consider how caching can increase performance.

You should read by PID when ever you need information other than relationships about a person.

####Sample Code—Read PID

In your browser, access the `read-PID.php` file in your PHP project directory. Enter a PID of a person in your sandbox, and examine the information displayed.


### Read Current User
When you read the current user, you get the information about the person who is currently logged in to FamilySearch. The information returned is the same detail as the information returned when you read a specific PID, but it should be the information for the current person logged in to FamilySearch.

#### Sample Code—Read Current User

In your browser, access the `read-user.php` file in your PHP project directory, and examine the information displayed.


### Read Person Relationships


#### Sample Code—Read Person Relationships

#### Configure the Code

**Important!** Your sample code must be configured.

* Login to the [FamilySearch developer site](https://familysearchcommunity.force.com/Developer/FSDev_CommunitiesCustomLogin?startURL=%2FFSDev_MyDevHomePage), and add `http://localhost:5000/familysearch-auth.php` as a Redirect URI to your registered FamilySearch app.
* Copy and paste your app key as the value of the CLIENT_ID constant (line 8 of familysearch-auth.php).
