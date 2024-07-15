The Db class provides a set of methods to interact with a MySQL database using PDO (PHP Data Objects). It facilitates operations such as establishing connections, executing queries (select, insert, update, delete), checking table existence, and handling errors through exception handling.

## Methods:
### connect() : PDO

Description: Establishes a connection to the MySQL database using PDO.
Returns: PDO object representing the database connection.

### select(string $query, array $var = array(), bool $assoc = false) : array|false|null

Description: Executes a SELECT query on the database.
Parameters:
* $query (string): SQL query string.
* $var (array): Optional. Array of variables to bind to the query.
* $assoc (bool): Optional. Whether to return results as an associative array (default is false).
Returns: An array of fetched records if successful, false on failure, or null if no records found.

### delete(string $query, array $var = array()) : int|null

Description: Executes a DELETE query on the database.
Parameters:
* $query (string): SQL query string.
* $var (array): Optional. Array of variables to bind to the query.
Returns: Number of affected rows (int) if successful, null on failure.

### insert(string $query, array $var = array()) : bool|string|null

Description: Executes an INSERT query on the database.
Parameters:
* $query (string): SQL query string.
* $var (array): Optional. Array of variables to bind to the query.
Returns: true if insertion successful, lastInsertId (string) if an auto-increment ID was generated, null on failure.

### update(string $query, array $var = array()) : bool

Description: Executes an UPDATE query on the database.
Parameters:
* $query (string): SQL query string.
* $var (array): Optional. Array of variables to bind to the query.
Returns: true if update successful, false on failure.

### create(string $query) : bool

Description: Executes a CREATE query on the database.
Parameters:
* $query (string): SQL query string.
Returns: true if creation successful, false on failure.

### tableIsExists(string $table) : bool

Description: Checks if a table exists in the database.
Parameters:
* $table (string): Name of the table to check.
Returns: true if the table exists, false otherwise.

## Usage
The `Db` class is designed to handle basic CRUD operations and database schema checks. It ensures proper error handling and utilizes PDO for secure database interactions in the Core package of the application.

This class is suitable for applications requiring robust database connectivity and query execution capabilities, ensuring efficient data manipulation and management.