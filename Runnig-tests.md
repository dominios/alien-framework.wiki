# Running unit tests on Windows #

Place downloaded `.phar` archive of PHPUnit framework in directory one level before project itself and navigate to that directory.

Then run from command line (assume php is already added to system path):

`php phpunit.phar --bootstrap alien-framework\test\autoload.php alien-framework\test\core\ -vvv --testdox --colors`

*Note: `alien-framework` is name of directory with project itself.*

## Modifications ##

* Append by `--filter [string]` to select only specific test to run by it's name