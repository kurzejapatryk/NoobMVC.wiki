The Mailer class in the NoobMVC framework is responsible for handling email communication using PHPMailer. It provides methods to send emails with support for attachments and various SMTP configurations.

## ::send(string $to, string $subject, string $message, array $Attachment = []) : bool

Description: Sends an email to the specified recipient with optional attachments.
Parameters:
* $to (string): Recipient's email address.
* $subject (string): Subject of the email.
* $message (string): Content/body of the email.
* $Attachment (array): Array of file paths for attachments (default: empty array).
Returns: `true` if the email is sent successfully, `false` otherwise.

## Functionality Details:

Initializes PHPMailer and configures SMTP settings based on constants (`MAIL_HOST`, `MAIL_USER`, `MAIL_PASS`, `MAIL_ENCRYPTION`, `MAIL_PORT`) defined in the application.
Supports different encryption methods (`ssl` or `tls`) for secure email transmission.
Handles exceptions using PHPMailer's Exception class, returning false on failure.

## Example Usage
```php
use Core\Mailer;

// Example usage of sending an email
$recipient = "recipient@example.com";
$subject = "Example Subject";
$message = "This is a test email.";
$attachments = ["/path/to/file1.pdf", "/path/to/file2.jpg"];

// Sending email
$result = Mailer::send($recipient, $subject, $message, $attachments);

if ($result) {
    echo "Email sent successfully.";
} else {
    echo "Failed to send email.";
}
```
## Summary
The `Mailer` class in NoobMVC simplifies email handling by encapsulating PHPMailer functionalities. It ensures secure and reliable email delivery with support for attachments and configurable SMTP settings. This documentation provides insights into its methods, parameters, usage example, and functionality summary within the NoobMVC framework.
