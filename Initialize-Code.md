Your code must be initialized in order to access the gedcomx-php SDK library as follows:

* If you are not already using other Composer managed libraries, you must add the [Composer Autoloader](https://getcomposer.org/doc/01-basic-usage.md#autoloading) to your project. The following line is already in tutorial.php to show how this is done.

    ```php
    require 'vendor/autoload.php';
    ```

* You must import desired classes for your project by using the `use` operator. The following line is already in tutorial.php to show how this is done.

    ```php
    use Gedcomx\Extensions\FamilySearch\Rs\Client\FamilySearchClient;
    ```
*  You must instantiate a FamilySearch client with an access token before initiating any FamilySearch API access. See tutorial.php or the sample app [session setup code](https://github.com/FamilySearch/gedcomx-php-sample-app/blob/master/src/includes/setup.php) for examples of how this initial setup is done.