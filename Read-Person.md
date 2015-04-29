# Read People Using the FamilySearch PHP SDK

This document applies to web apps that use PHP to connect to the FamilySearch API. Explanations, suggestions, and code samples are provided for the following types of person read operatons:

 - Read person ID (PID)
 - Read current user
 - Read person with relationships

## Prerequisites

* Setup as described in the FamilySearch PHP SDK [Getting Started—Authentication](https://github.com/FamilySearch/gedcomx-php/wiki/Getting-Started%E2%80%94Authentication) document.

### Person Read Setup

#### Create a Project

Place the example files in your FamilySearch PHP SDK test project directory. Copy or download a zip file of the [person read example files](https://gist.github.com/fsdevsupport/3df6221567e40851eeec). At this point, make sure you have the following files in your project directory: 

```sh
familysearch-auth.php
read-pid.php
read-user.php
read-relationships.php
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

The information your read is cached in local memory so that you can potentially increase the performance of your app. See the [Caching guide](https://familysearch.org/developers/docs/guides/caching), to consider how caching can increase performance.

You should read by PID when ever you need information other than relationships about a person.

####Sample Code—Read PID

In your browser, access the `read-PID.php` file in your PHP SDK project directory (at [http://localhost:5000/read-PID.php](http://localhost:5000/read-PID.php) if you are using the embedded server). Enter a PID of a person in your sandbox, and examine the information displayed.

### Read Current User
When you read the current user, you get the information about the person who is currently logged in to FamilySearch. The information returned is the same detail as the information returned when you read a specific PID, but it is the information for the current person logged in to FamilySearch.

#### Sample Code—Read Current User

In your browser, access the `read-user.php` file in your PHP SDK project directory (at [http://localhost:5000/read-user.php](http://localhost:5000/read-user.php) if you are using the embedded server), and examine the information displayed. 


### Read Person Relationships
When you read a person with relationships, you are given the following information:
 - Personal information of the person
 - Links to the following relationships:
    - "artifacts" 
    - "change-history" 
    * "child-relationships"
    * "children"
    * "collection" 
    * "descendancy" 
    * "discussion-references"
    * "evidence-references"
    * "matches"
    * "merge"
    * "non-matches" 
    * "notes"
    * "parent-relationships"
    * "parents"
    * "person-with-relationships" 
    * "person"
    * "portrait"
    * "portraits"
    * "source-descriptions"
    * "source-references"
    * "spouse-relationships"
    * "spouses" 
 
#### Sample Code—Read Person Relationships

In your browser, access the `read-relationships.php` file in your PHP SDK project directory (at [http://localhost:5000/read-relationships.php](http://localhost:5000/read-relationships.php) if you are using the embedded server), and examine the information displayed.

#Congratulations!

You have just used three of the Person Read resources to access FamilySearch person information by using the FamilySearch PHP SDK. 