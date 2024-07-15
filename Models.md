## Models
To facilitate working with the database, the framework uses models. A model represents the structure of a database table. The model class name must be the same as the file name and be in the Models namespace (`namespace Models;`). The `id` and `table` fields are very important. The `id` field should be public (`public $id;`), the `table` field should be a private static field (`private static $table = 'table_name'`), and the `schema` field should be protected static and contain the table schema. Classes that are models should extend the `Core\Models` class. The model class can optionally include additional methods.
Example of a table model:

```php
namespace Models;

use Core\Model;

class User extends Model{

    private static $table = 'users';

    protected static $schema = array(
        'id' => "INT PRIMARY KEY AUTO_INCREMENT",
        'created_time' => 'TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP',
        'user_name' => "VARCHAR(100) NOT NULL UNIQUE",
        'name' => "VARCHAR(100)",
        'surname' => "VARCHAR(100)",
        'password' => "VARCHAR(255) NOT NULL",
        'email' => "VARCHAR(255) UNIQUE",
        'role' => "INT",
        'notes' => "TEXT",
    );

    public $id;
    public $user_name;
    public $name;
    public $surname;
    public $password;
    public $email;

    public function setPassword(string $password) : void
    {
        $this->password = md5($password.SALT);
    }
}
```

### Constructor and .get()
To retrieve a user from the database, simply create a new object and pass the user's id as an argument to the constructor method:

```php
// ...
use Models\User;
// ...
$User = new User($id);
// ...
```
Or we can use the `.get()` method:

```php
// ...
use Models\User;
// ...
$User = new User();
$User->id = $id;
$User->get();
// ...
```

### .save()
#### New record
To create a new record, we use the `.save()` method for an object where the id field is `NULL` or `0` (by default, a new object has `ID = NULL`):

```php
// ...
use Models\User;
// ...
$User = new User();
$User->name = "John";
$User->surname = "Doe";
$User->setPassword("password123");
$User->email = 'john.doe@example.com';
$User->save();
// ...
```

#### Updating a record
Updating a record is similar, but the record with the specified id will be updated:

```php
// ...
use Models\User;
// ...
$User = new User($id);
$User->name = "Peter";
$User->save();
// ...
```
In this way, only the user's name in the existing record has been changed.

### .delete()
To delete records, we use the `.delete()` method:

```php
// ...
use Models\User;
// ...
$User = new User($id);
$User->delete();
// ...
```

### .find()
There is also a method to search for a single record. It is the `.find()` method. It uses a field that contains a value. However, if multiple records meet the specified criteria, only one will be returned!

```php
// ...
use Models\User;
// ...
$User = new User();
$User->name = 'John';
$User->surname = "Doe";
$User->find();
// ...
```

### ::getAll()
The model itself has an additional static method `getAll($where = array(), $order = "id ASC")`, which returns a list of all objects from the database or only selected ones by passing an array of criteria as an argument.

```php
// ...
use Models\User;
// ...
$all_Users = User::getAll();
$KowalskiUsers = User::getAll(array('surname' => "Kowalski"));
$KowalskiUsers = User::getAll(array('surname' => "Kowalski", "name DESC"));
// ...
```

### ::createTable()
The ::createTable() method automatically creates a table in the database if it does not already exist, based on the model's $schema.

### ::dropTable()
The ::dropTable() method deletes the table from the database.

```php
// Create the table
User::createTable();

// Drop the table
User::dropTable();
```

### ::getTableName()
The getTableName() method in the model class returns the name of the table associated with the model. It is useful when dynamically retrieving the table name in various database-related operations.

Example implementation in the User class:

```php
namespace Models;

use Core\Model;

class User extends Model {
    private static $table = 'users';

    // ...

    public static function getTableName() {
        return self::$table;
    }

    // ...
}
```
Using getTableName() allows obtaining the table name elsewhere in the code, such as when creating SQL queries or manipulating data, without directly accessing the private $table field.

### ::getTableSchema()

The getTableSchema() method returns the schema of the table defined in the model. This schema specifies the structure of columns in the table, including data types, constraints (e.g., primary keys, uniqueness), default values, etc. It is useful for automatically creating or updating tables in the database to ensure consistency with the data model in the application.

Example implementation in the User class:

```php
namespace Models;

use Core\Model;

class User extends Model {
    private static $table = 'users';

    protected static $schema = array(
        'id' => "INT PRIMARY KEY AUTO_INCREMENT",
        'created_time' => 'TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP',
        'user_name' => "VARCHAR(100) NOT NULL UNIQUE",
        'name' => "VARCHAR(100)",
        'surname' => "VARCHAR(100)",
        'password' => "VARCHAR(255) NOT NULL",
        'email' => "VARCHAR(255) UNIQUE",
        'role' => "INT",
        'notes' => "TEXT",
    );

    // ...

    public static function getTableSchema() {
        return self::$schema;
    }

    // ...
}
```
Using getTableSchema() allows accessing the table structure in other parts of the application, which is helpful during operations like creation, modification, or analysis of the table structure without needing to repeat the schema definition in different parts of the code.

### Custom methods
We can extend the model with our own methods:

```php
namespace Models;
use Core\Model;
use Core\Db;

class User extends Model{

    public $id;
    public $table = 'users';

    public $user_name;
    public $name;
    public $surname;
    public $password;
    public $email;


    public function getByUserName(string $user_name) : User
    {
        $table = $this->table;
        if($user_name){
            $SQL = "SELECT * FROM ".$table." WHERE user_name = ? LIMIT 1";
            $params = Db::select($SQL, array($user_name), true);
            foreach($params as $key => $val){
                $this->{$key} = $val;
            }
        }
        return $this;
    }
}
```