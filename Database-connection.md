# Types of database connections

As of Aug 10 2024, Gravity2 only allows for Mysql pdo connection

# Required data
The enviroment variables for the `mysql_database` must be set  
just like the [example]([enviroment variables](https://github.com/Angel-del-dev/Gravity-V2/wiki/Enviroment-variables))

## Mysql PDO example
```php
use lib\connection\Mysql
$db = new Connection();
$sql = $db->newQuery('show tables');
/* Data will contain a dataset with the query result */
$data = $sql->Execute();
// Do not forget to close the connection
$sql->close();
```

## Parameters
```php
$sql = $db->newQuery('select * from table_name where id = :id');
$sql->params->id = 23
```
