# Usage
```php
use lib\middleware\Middleware;
```

# Creating the default auth middlewares
```php
/*
 define_essentials() will create the following middlewares
 Simple-Auth, Bearer-Auth
*/
Middleware::define_essentials();
```
# Define custom middlewares
```php
/**
 @param $class must be with the following notation: ClassName::class
 The function to verify the middleware must be static
*/
Middleware::define(string $key, $class, string $function);
```

# Effects of middleware in a route or set of routes
## Notation
```php
Middleware::on(string $key, callable $closure_containing_routes);
```
## Example
```php
Middleware::on('Simple-Auth', function() {
    Route::Get('/', Index::class, 'GetIndexView');
});
```
