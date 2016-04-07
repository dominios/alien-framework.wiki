# Running unit tests on Windows #

1. Go to project directory and install application:
`composer install`

2. Run following command:
`vendor\bin\phpunit.bat -c phpunit.dist.xml -vvv --colors`

## Modifications ##

* Append by `--filter [string]` to select only specific test to run by it's name