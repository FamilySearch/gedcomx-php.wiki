# Read Family Using the FamilySearch PHP SDK

This document applies to web apps that use PHP to connect to the FamilySearch API. Explanations, suggestions, and code samples are provided for the following objectives:
* Read person records of immediate family members (spouses, children, parents, siblings) 
* Explain alternative methods of finding family members and the advantages of one method over another.

## Prerequisites

* Establish the operating environment described in the FamilySearch PHP SDK [Getting Started—Authentication](https://github.com/FamilySearch/gedcomx-php/wiki/Getting-Started%E2%80%94Authentication) document. You should have the PHP SDK library (gedcomx-php) loaded, a PHP server running, and an access token retrieved.

### Family Read Setup

#### Create a Project

Copy or download a zip file of the [family read example files](https://gist.github.com/fsdevsupport/3df6221567e40851eeec) into your FamilySearch PHP SDK test project directory. At this point, make sure you have the following files in your project directory: 

```sh
familysearch-auth.php
read-spouse.php
read-child.php
read-parent.php
enter-pid.php
```

## Usage
 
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

The information you read is cached in local memory so that you can potentially increase the performance of your app. See the [Caching guide](https://familysearch.org/developers/docs/guides/caching), to consider how caching can increase performance.

Read a person record by PID when you have a PID and you need just the information about the person.

####`Sample Code—Read PID`

In your browser, access the `enter-pid.php` file (at [http://localhost:5000/enter-pid.php](http://localhost:5000/enter-pid.php) if you are using the embedded server) and enter a PID of a person in your sandbox. You can get a PID by logging in to your sandbox and viewing a person's information. 

The app will access the `read-PID.php` file in your PHP SDK project directory and display information about the person.

### Read Current User
When you read the current user, you get the information about the person who is currently logged in to FamilySearch. The information returned is the same detail as the information returned when you read a person by specific PID, but it is the information for the current person logged in to FamilySearch.

This is just an easy way to get information (such as PID) about the current user. You might use this function as a starting point to begin traversing a tree.

####`Sample Code—Read Current User`

In your browser, access the `read-user.php` file in your PHP SDK project directory (at [http://localhost:5000/read-user.php](http://localhost:5000/read-user.php) if you are using the embedded server), and examine the information displayed. 


### Read Person Relationships
When you read a person with relationships, you get the same person information that is returned when you read a person by PID, plus the following relationships information:
 - Couple relationships—Identifies who the person is designated as a couple with. This could be a spouse, or joint parent (biological or adoptive).
 - Parent Child relationships—Identifies each known individual parent of a child (biological or adoptive)
 - Child and Parents relationships—Identifies the couples related to the child
and the relationships of the child to those parents. You can quickly locate spouses, children, and parents of the person, and identify whether the child is adopted or biological.

Read a person with relationships in order to traverse a tree.
 
####`Sample Code—Read Person Relationships`

In your browser, access the `read-relationships.php` file in your PHP SDK project directory (at [http://localhost:5000/read-relationships.php](http://localhost:5000/read-relationships.php) if you are using the embedded server), and examine the information displayed.

#Congratulations!

You have just used three of the Person Read resources to access FamilySearch person information by using the FamilySearch PHP SDK. 

For more PHP SDK sample code see the [PHP SDK functional test suite](https://github.com/FamilySearch/api-tests/tree/master/gedcom-php-api-tests/tests/Functional).