Your code must be initialized in order to access the gedcomx-php SDK library as follows:

* If you are not already using other Composer managed libraries, add the [Composer Autoloader](https://getcomposer.org/doc/01-basic-usage.md#autoloading) to your project. Add the following line to your code.

    ```php
    require 'vendor/autoload.php';
    ```

* Desired classes are imported for your project by using the `use` operator. Add the following line to your code.

    ```php
    use Gedcomx\Extensions\FamilySearch\Rs\Client\FamilySearchClient;
    ```
*  Instantiate a FamilySearch client with an access token before initiating any FamilySearch API access. See the [session setup code](https://github.com/FamilySearch/gedcomx-php-sample-app/blob/master/src/includes/setup.php).