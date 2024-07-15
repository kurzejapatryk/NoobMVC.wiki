The Response class in NoobMVC is essential for managing and rendering views, handling data, and redirecting requests within the application. Below is a comprehensive documentation of its functionalities and usage.

* Class: Response
* Namespace: Core
* Dependencies: Smarty, Core\Debuging, Models\Setting

# Methods

## `assign(string $name, string $value) : void`
* Description: Adds variables to the view template.
* Parameters:
** $name (string): Variable name in the view template.
** $value (string): Variable value in the view template.

## `getData() : array`
* Description: Retrieves the data array containing application-wide variables.
* Returns: Array containing application settings and other data.

## `displayPage(string $view) : void`
* Description: Displays the specified view template.
* Parameters:
** $view (string): View file path relative to the Views directory.

## `getPage(string $view) : string`
* Description: Returns the view template as an HTML string.
* Parameters:
** $view (string): View file path relative to the Views directory.
* Returns: HTML string of the rendered view template.

## `redirect(string $location) : void`
* Description: Redirects the user to the specified location using HTTP header.
* Parameters:
** $location (string): URL to redirect to.

## Usage Example
```php
use Core\Response;

// Example of assigning variables and displaying a page
$resp = new Response();
$resp->assign('pageTitle', 'Welcome to NoobMVC');
$resp->displayPage('home/index.tpl');

// Example of redirecting to another page
Response::redirect('login.php');
```

# Notes
The `Response` class uses Smarty for template rendering, allowing separation of PHP logic and HTML presentation.
It includes methods for assigning variables to templates (`assign()`), retrieving data (`getData()`), displaying pages (`displayPage()`), fetching page content (`getPage()`), and redirecting users (`redirect()`).
SQL debugging information (`SQL_DEBUG_HTML`) is optionally included in rendered pages when `SQL_DEBUG` is enabled.

# Summary
The Response class in NoobMVC simplifies the management of views and responses within the application. By encapsulating template rendering and redirection functionalities, it enhances code organization and facilitates the development of dynamic web applications.

