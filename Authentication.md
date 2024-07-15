The Authentication class in the NoobMVC framework manages user authentication, session handling, and password reset functionalities. It provides methods to check user login status, manage sessions, log in and out users, and reset passwords securely.

## How it Works
The Authentication class interacts with the Session, User, and ResetPasswordCode models to handle user authentication:

* Session Handling: Manages user sessions, verifies session validity, and restarts sessions if necessary.
* User Authentication: Provides methods to log in users based on username and password, with optional administrator access.
* Password Management: Allows password reset functionality by generating reset codes and sending them via email.
* User Role Checking: Supports checking if the logged-in user is an administrator.

## Key Features
* Session Management: Automatically manages user sessions, renewing them when required and restarting them if expired.
* Password Reset: Securely generates and sends reset codes via email for users to reset their passwords.
* User Authentication: Handles user login securely, checking credentials against stored hashes.
* User Role Verification: Includes functionality to check if the logged-in user has administrative privileges.

## Methods

### __construct(bool $renew = true)

Description: Initializes the Authentication object, checks if a user session exists, and manages session renewal if specified.
Parameters:
* $renew (bool): Optional. Determines whether to renew the session if it's active and not expired (default is true).
Usage: Automatically checks and manages user sessions upon object instantiation.

### restartSession() : void

Description: Resets the current session by regenerating the session ID and initializing a new User object.
Parameters: None.
Usage: Used internally to reset sessions when they expire or need to be restarted.

### gen_auth_key(int $length = 128) : string

Description: Generates a random authentication key of a specified length.
Parameters:
* $length (int): Optional. Length of the authentication key (default is 128).
Returns: A randomly generated authentication key concatenated with a timestamp hash.
Usage: Used to generate unique authentication keys for secure user sessions.

### isLogin() : bool

Description: Checks if a user is currently logged in.
Returns: true if a user is logged in, false otherwise.
Usage: Allows verification of user login status in the application.

### isAdmin() : bool

Description: Checks if the logged-in user has administrator privileges.
Returns: true if the user is logged in as an administrator (User role equals 1), false otherwise.
Usage: Useful for restricting access to administrative features based on user roles.

### getUser() : User

Description: Retrieves the current user object associated with the authenticated session.
Returns: An instance of the User class representing the current logged-in user.
Usage: Allows access to user details and attributes throughout the application.

### logout() : void

Description: Logs out the current user by expiring their session and resetting session variables.
Parameters: None.
Usage: Initiates the logout process, invalidating the current session and resetting user state.

### login(string $user_name, string $password, bool $admin = false) : bool

Description: Attempts to authenticate a user based on provided username and password.
Parameters:
$user_name (string): Username of the user trying to log in.
$password (string): Password of the user trying to log in.
$admin (bool): Optional. Specifies whether the user is attempting to log in as an administrator (default is false).
Returns: true if login is successful, false otherwise.
Usage: Handles user authentication, verifies credentials against stored hashes, and manages session creation upon successful login.

### genPassword(int $length = 12) : string

Description: Generates a random password of specified length.
Parameters:
* $length (int): Optional. Length of the generated password (default is 12).
Returns: A randomly generated password string.
Usage: Useful for generating secure passwords for new user registrations or password resets.

### genResetCode(int $length = 6) : string

Description: Generates a random reset code of specified length.
Parameters:
* $length (int): Optional. Length of the generated reset code (default is 6).
Returns: A randomly generated reset code string consisting of numeric characters.
Usage: Generates codes used in the password reset process for verifying user identity.

### resetPassword(User $User) : bool

Description: Initiates the password reset process for a specified user by generating a reset code and sending an email.
Parameters:
* $User (User): User object for which the password reset is requested.
Returns: true if the reset process succeeds (email sent and code saved), false otherwise.
Usage: Handles the password reset procedure, including code generation, email sending, and database entry for reset codes.


## Example Usage
```php
use Core\Authentication;
use Models\User;

// Initialize Authentication
$auth = new Authentication();

// Example usage of logging in a user
$username = "example_user";
$password = "secure_password";
$isAdmin = false;

if ($auth->login($username, $password, $isAdmin)) {
    echo "Login successful.";
} else {
    echo "Login failed. Please check your credentials.";
}

// Example usage of resetting a user's password
$user = new User();
$user->getByUserName($username);

if ($auth->resetPassword($user)) {
    echo "Password reset email sent successfully.";
} else {
    echo "Failed to reset password. Please try again later.";
}
```
## Summary
The `Authentication` class simplifies user authentication and session management in web applications built with the NoobMVC framework. It provides secure methods for user login, session handling, password reset, and administrator role verification. By encapsulating these functionalities, it ensures robust and secure user authentication processes.