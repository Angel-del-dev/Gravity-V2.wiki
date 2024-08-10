# Enviroment file

The enviroment file can be located in `ini.json` at the project's root folder

# Contents
The `ini` file is separated into sections/blocks  
each block containing certain information.  
The following example is referencing `mysql` connection data
```json
{
    "mysql_database": {
        "host": "",
        "database": "",
        "user": "",
        "password": ""
    }
}
```

# Accessing eviroment variables
```php
// Including Utils::class
use lib\components\Utils;

Utils::INI();
/*
 INI() will return an stdClass with the parsed enviroment variables 
*/
```