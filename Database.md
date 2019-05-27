## Features
* Works with PDO.
* Model support.
* Quick and reliable.
* Query builder.

## Table of contents
MENU HERE!

## Supported engines
* `Columba\Database\MySQLDatabaseDriver`
* `Columba\Database\MSSQLDatabaseDriver`
* `Columba\Database\SQLiteDatabaseDriver`
* `Columba\Database\SQLiteMemoryDatabaseDriver`

## Usage
All code examples use the `$database` variable as an instance.

#### Create an instance
```php
use Columba\Database\MySQLDatabaseDriver;

$database = new MySQLDatabaseDriver('host', 'database', 'username', 'password');
```

#### Prepared statements
```php
$smt = $database->prepare('SELECT * FROM user WHERE id = :userId');
$smt->bind(':userId', 1, PDO::PARAM_INT);
$result = $smt->execute();
```

#### Raw query
```php
$database->exec('UPDATE stats SET last_update = UNIX_TIMESTAMP()');
```

#### Functions and procedures
```php
// Function
$result = $database->callFunction('GET_INSTALL_COUNT', /*list with params*/ 3, 'active');

// Procedure
$output = [
	'new_total' => PDO::PARAM_INT,
	'new_records' => PDO::PARAM_INT
];
$database->executeProcedure('PROCESS_EVENTS', /*array with input params*/[3], $output);

// $output now has the output parameter values from PROCESS_EVENTS.
```




