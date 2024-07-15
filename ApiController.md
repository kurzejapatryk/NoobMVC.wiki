The ApiController class within the NoobMVC framework is responsible for managing API responses and generating JSON-format responses. Below is a detailed description of its functions and usage.

* Class: ApiController
* Namespace: Core

## Properties
* VERSION
** Type: public string
** Description: API version, fetched from the global constant API_VERSION.

* ERROR
** Type: public bool
** Description: Flag indicating whether an error occurred during request processing. Default is false.

* MSG
** Type: public string
** Description: Text message indicating the response status. Default is "OK!".

* RESULT
** Type: public stdClass
** Description: Object holding API response data.

## Contructor
The constructor initializes the ApiController object, setting the VERSION to the value fetched from API_VERSION and creates an empty RESULT object as stdClass.

## Methods
### set(string $name, $value) : self

* Description: Sets the response value.
* Parameters:
** $name (string): Name of the value.
** $value (mixed): Value to set.
* Returns: Current ApiController object.
* Notes: If $name is "ERROR" or "MSG", sets the ERROR flag or MSG message respectively; otherwise sets the value in the RESULT object.

### getJSON() : string|false

* Description: Generates JSON response.
* Returns: JSON representation of the current ApiController object, or false on JSON encoding failure.

### display(bool $header = true) : void

* Description: Displays JSON response.
* Parameters:
** $header (bool): Whether to set JSON header (default true).
* Returns: None.
* Notes: If $header is true, sets HTTP header Content-Type to application/json before displaying the response.

## Usage Example
```php
use Core\ApiController;

// Creating a new ApiController object
$apiResponse = new ApiController();

// Setting values
$apiResponse->set('ERROR', true)
            ->set('MSG', 'Error processing request')
            ->set('data', $responseData);

// Displaying JSON response
$apiResponse->display();
```

## Summary
The ApiController class in NoobMVC allows for managing API responses by setting values, generating JSON responses, and directly displaying responses with appropriate HTTP headers. It is a key tool for effective API creation and handling in web applications.

This documentation has been prepared in accordance with the ApiController class documentation in NoobMVC, providing descriptions of methods, properties, usage examples, and a summary of the class functionality.
