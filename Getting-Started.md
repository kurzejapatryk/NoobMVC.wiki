## Instalation
To install the framework, you need to execute the following command in the terminal:
```bash
composer create-project kurzejapatryk/noobmvc:dev-master you-project-name
```
or clone the repository and install the dependencies:
```bash
git clone git@github.com:kurzejapatryk/NoobMVC.git
composer install
```

## Configuration Files
Application settings are located in the Configs directory. Each file is responsible for a different aspect of the application.
1. Database.php - Database connection settings.
2. Debuging.php - Application debugging settings.
3. Init.php - Default controller settings for the application.
4. Locale.php - Language, date, and time settings.
5. Mailer.php - Email server settings for sending emails.
6. System.php - Application address, version, and access paths settings.

After completing the configuration, you can automatically create tables in the database using the command:
```bash
php noob.php -i
```
Alternatively, you can use the command:
```bash
php noob.php -ipassword123
```
This command will create the tables and add a user with the username "admin" and the password "password123" with administrator privileges.

## Server Setup
You can use a traditional server like Apache, Nginx, or XAMPP to run the application. Alternatively, you can create a Docker container using the command:

```bash
docker compose up --build -d
```
Adding the `--watch` flag will automatically synchronize changes between the code and the Docker container.

This setup will automatically create a container with the project on port `80`, a container with a MySQL database on port `3306`, and a container with PHPMyAdmin accessible on port `8080`.