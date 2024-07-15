The application supports multiple languages using language files stored in the Language directory. Each language file is named according to its ISO 639-1 two-letter language code (e.g., `en` for English, `fr` for French).

## Language File Structure
Each language file (`Language/{language_code}.php`) follows a defined structure:

```php
<?php
/************************************************|
|* Description | Language file - ENGLISH        *|
|************************************************/

define('LANG', array(
    /* General */
    "hello" => "Hello World!",
    "username_or_password_is_invalid" => "Your username or password is invalid.",
    "login_btn" => "Login",
  
    /* Months */
    "months" => [
        '01' => "January",
        '02' => "February",
        '03' => "March",
        '04' => "April",
        '05' => "May",
        '06' => "June",
        '07' => "July",
        '08' => "August",
        '09' => "September",
        '10' => "October",
        '11' => "November",
        '12' => "December",
        /* Short months */
        "Jan" => "JAN",
        "Feb" => "FEB",
        "Mar" => "MAR",
        "Apr" => "APR",
        "May" => "MAY",
        "Jun" => "JUN",
        "Jul" => "JUL",
        "Aug" => "AUG",
        "Sep" => "SEP",
        "Oct" => "OCT",
        "Nov" => "NOV",
        "Dec" => "DEC",
    ],

    /* Validation errors */
    "val_errors" => [
        "val_pattern" => "Invalid data format.",
        "val_required" => "This field is required.",
        "val_min" => "The value is too small.",
        "val_max" => "The value is too large.",
        "val_equal" => "The value should be equal to ",
        "val_file_max_size" => "The file is too large.",
        "val_file_ext" => "Invalid file format.",
    ],

    /* Error pages */
    "404" => "This page does not exist.",
    "500" => "Internal server error."
));

```
## Configuration
The language to be used is configured in Configs/Locale.php. The default language can be set here, and the application will load the corresponding language file based on this configuration.

## Usage
The language constants defined in the language files can be accessed globally throughout the application using the LANG constant array. For example, to display a message in the current language:
```php
echo LANG['hello']; // Outputs: Hello World!
echo LANG['val_errors']['val_required']; // Outputs: This field is required.
echo LANG['months']['01']; // Outputs: January
```

## Switching Languages
To switch the language dynamically:

* Modify Configs/Locale.php to set the desired language code.
* The application will automatically load the corresponding language file based on this configuration.

## Error Handling
If a requested language file (Language/{language_code}.php) does not exist or cannot be loaded, the application will fall back to a default language (usually English) specified in the application settings.



