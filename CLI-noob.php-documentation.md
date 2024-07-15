The CLI client provided in this PHP script serves as a command-line interface for initializing and managing a NoobMCV application. Below are the functionalities and options available:

## PHP Version Check
The CLI client checks if the PHP version meets the minimum requirement (PHP 7.4+). If the version is below 7.4, it terminates and displays an error message.

## Command-Line Options
### Standard Options:
* `-h` or `--help`: Displays usage instructions and available options.
* `-v` or `--version`: Shows application details including version and core information.
* `-i` or `--init [PASSWORD]`: Initializes the application by creating necessary database tables. If a password is provided, it creates an admin user with the specified password.
### Test Option:
`--testdb`: Enables test database configuration for CI (Continuous Integration) service.
###Debug Mode
When `--debug` or `-d` option is provided, debug mode is enabled:
* Error reporting is set to display all errors.
* Debug mode message is shown indicating debug mode is active.

## Examples
```bash
php noob.php -h
php noob.php --help
php noob.php -ipassword123456
php noob.php --init=password123456
```
