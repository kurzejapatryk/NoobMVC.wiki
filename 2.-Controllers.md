# Controllers in NoobMVC
Controllers in NoobMVC play a crucial role in handling user interactions and managing application responses. The NoobMVC framework follows a convention where controllers are invoked based on URL parameters, enabling dynamic flow control within the application.

## Addressing Convention
In NoobMVC, controllers are invoked according to the following addressing convention:

* URL Address: `example.com/Controller/Action`
In the example above:

* `Controller` refers to the controller name that will handle the request.
* `Action` refers to a specific method or action within the controller that will be called in response to the request.

### Example
For the URL `example.com/User/login`:

* NoobMVC will call the UserController.
* Within the UserController, the login() method will be executed.

```php
namespace Controllers;

use Core\Response;

class User {

    public static function login() {
        $resp = new Response();
        // User login logic
        $resp->displayPage('user/login.tpl');
    }
}
```

All controllers are located in the `/Controllers` directory.

