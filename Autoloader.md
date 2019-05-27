## Features
* Easy to use.
* Autoload classes, interfaces and traits in the registered directories.
* Preload an entire directory whenever you want.
* Preload a class, interface or trait whenever you want.

## Usage
```php
use Columba\Autoloader;

$autoloader = new Autoloader();
$autoloader->addDirectory('/path/to/awesome/project/src');
$autoloader->register();
```

#### Add namespace hints
```php
$autoloader->addDirectory('./vendor/Cappuccino/src', 'Cappuccino\\');
```

#### Preload directory
```php
// Normal
$autoloader->loadDirectory('./vendor/Cappuccino/src/Util');

// Recursive
$autoloader->loadDirectory('./vendor/Cappuccino/src/Router', true);
```
