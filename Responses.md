# Various types of data can be returned from a request

## Raw data

This type of data can be any php data, for example an array, but it will be transformed to a `JSON`

### Specific format
* Response types
  + 'text/json'
  + 'text/xml'
  + 'text/html'
```php
return Response::Handle(array|stdClass|string|int|bool $result, string $type);
```

### Views
Returning a [view](https://github.com/Angel-del-dev/Gravity-V2/wiki/Views) will show the `HTML` in a browser

```php
/**
* @param string $view_route already points to '/views/' and must not contain a file extension
*/
return View::Render(string $path, array $variables);
```

### Response template

```php
use lib\components\Response;
/*
 stdClass[
  'ok' = true,
  'message' = ''
]
*/
return Response::Format();
```