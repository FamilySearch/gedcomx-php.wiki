Your code must be initialized in order to access the gedcomx-php SDK library as follows:

* If you are not already using other Composer managed libraries, you must add the [Composer Autoloader](https://getcomposer.org/doc/01-basic-usage.md#autoloading) to your project. This is done with the following line of code which is already placed in tutorial.php for you to see.

    ```php
    require 'vendor/autoload.php';
    ```

* Desired classes are imported for your project by using the `use` operator. You must add the following line to your code which is already place in tutorial.php for you to see.

    ```php
    use Gedcomx\Extensions\FamilySearch\Rs\Client\FamilySearchClient;
    ```
*  Instantiate a FamilySearch client with an access token before initiating any FamilySearch API access. See tutorial.php or the sample app [session setup code](https://github.com/FamilySearch/gedcomx-php-sample-app/blob/master/src/includes/setup.php) to see examples of how this initial set up is done.