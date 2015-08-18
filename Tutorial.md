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
```
[](http://localhost:5000/tutorial.php)
```
## Edit tutorial.php as instructed.
Open your tutorial.php file in an editor in order to make changes as instructed throughout the tutorial.
You will need your app key for the first step of the tutorial. You can find your app key on the FamilySearch Developer website on the [My Apps](https://grms.force.com/Developer/FSDev_MyAppsListPage) page.

## The PHP SDK Documentation
The Client RS namespace documentation contains reference to most of the FamilySearch related methods you use to access data.

For example, to read a person's name, you would go to the Rs/Client namespace. There you will find many person methods, one of which is getPerson(). The response to getPerson() puts you in the person state which has the getDisplayExtension() method. The response to getDisplayExtension() puts you in the Display Properties state which has the method to getName(). 

## What Next?
You might want to examine the sample app as your next step, or simply get started coding on your own.
