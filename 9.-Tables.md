Class `Tables` provides static methods to access and retrieve values from PHP superglobal arrays like `$_POST`, `$_GET`, `$_COOKIE`, and `$_SESSION`. Each method checks if a specific key exists in the corresponding array and returns the value if found, otherwise it returns false or nothing (`void`).

## ::POST(string $key) : mixed|false
Description: Checks if a value exists in the `$_POST` array and returns it.
Parameters:
* $key (string): Array key.
Returns: The value from `$_POST` corresponding to the key, or false if it doesn't exist.

## ::GET(string $key) : mixed|false
Description: Checks if a value exists in the `$_GET` array and returns it.
Parameters:
* $key (string): Array key.
Returns: The value from `$_GET` corresponding to the key, or false if it doesn't exist.

## ::COOKIE(string $key) : mixed|void
Description: Checks if a value exists in the `$_COOKIE` array and returns it.
Parameters:
* $key (string): Array key.
Returns: The value from `$_COOKIE` corresponding to the key, or nothing if it doesn't exist.

## ::SESSION(string $key) : mixed|void
Description: Checks if a value exists in the `$_SESSION` array and returns it.
Parameters:
* $key (string): Array key.
Returns: The value from `$_SESSION` corresponding to the key, or nothing if it doesn't exist.

## Summary
The `Tables` class in NoobMVC facilitates handling of arrays (`$_POST`, `$_GET`, `$_COOKIE`, `$_SESSION`) by providing methods to fetch values securely. It ensures easy access to user-submitted data and session information, enhancing application security and reliability.

This documentation covers the methods, properties, usage examples, and functionality summary of the `Tables` class in NoobMVC.