# Read Family Using the FamilySearch PHP SDK

This document applies to web apps that use PHP to connect to the FamilySearch API. Explanations, suggestions, and code samples are provided for the following objectives:
* Read person records of immediate family members (spouses, children, parents, siblings) 

## Prerequisites

* Establish the operating environment described in the FamilySearch PHP SDK [Authentication](https://github.com/FamilySearch/gedcomx-php/wiki/1.-Authenticate) document. You should have the PHP SDK library (gedcomx-php) loaded, a PHP server running, and an access token retrieved.

### Family Read Setup

Copy or download a zip file of the [family read example files](https://gist.github.com/fsdevsupport/ff7f14dcc147a7fbb02d) into your FamilySearch PHP SDK test project directory. At this point, make sure you have the following files in your project directory: 

```
familysearch-auth.php
read-spouses.php
read-children.php
read-parents.php
```

## Usage
 
### Read Spouses

When you read the spouses of a person, you receive the following information:
 - The person's vital information
     - Living status
     - Gender
     - Name
     - Conclusion information
     - Source information
 - The spouse's vital information 
 - The couple relationships information
 - Links to the children of couples 

The information you read is cached in local memory so that you can potentially increase the performance of your app. See the [Caching guide](https://familysearch.org/developers/docs/guides/caching), to consider how caching can increase performance.

Read a person's spouses to get vital statistics of spouses (couples). and get information about children of couples.

####`Sample Code—Read Couples`

Access the `read-spouses.php` file (at [http://localhost:5000/read-spouses.php](http://localhost:5000/read-spouses.php) if you are using the embedded server). The app will display spouse and couples information, and information about children of couples.

### Read Children
When you read the children of a person, you get the relationships of children to the person, and the relationships of the parents of those children. You can extract vital information about the person, the children, and the parents of the children from the links in the relationships information.

Read a person's children in order to identify the relationships of a person's children and corresponding parents of those children.

####`Sample Code—Read Children`

In your browser, access the `read-children.php` file in your PHP SDK project directory (at [http://localhost:5000/read-children.php](http://localhost:5000/read-children.php) if you are using the embedded server), and examine the information displayed. 


### Read Parents
When you read a person's parent, you get the vitals of the person, the person's children, and the person's spouse. You also get the following relationship information: 
 - Couple relationships—Identifies who the person is designated as a couple with. This could be a spouse, or joint parent (biological or adoptive).
 - Parent Child relationships—Identifies each known individual child of the person (biological or adoptive)
 - Child and Parents relationships—Identifies the couples related to each child and the relationships of the child to those parents. You can quickly locate spouses, children, and parents of the person, and identify whether the child is adopted or biological.

Read a person's parents in order to get immediate family vital information and to traverse a tree.
 
####`Sample Code—Read Parents`

In your browser, access the `read-parents.php` file in your PHP SDK project directory (at [http://localhost:5000/read-parents.php](http://localhost:5000/read-parents.php) if you are using the embedded server), and examine the information displayed.

#Congratulations!

You have just used three of the Family Read resources to access FamilySearch person information by using the FamilySearch PHP SDK. 

For more PHP SDK sample code see the [PHP SDK functional test suite](https://github.com/FamilySearch/api-tests/tree/master/gedcom-php-api-tests/tests/Functional).