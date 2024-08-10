# Handling a `GET` request

With the route `Route::Get('/user/{id:int}/article/{slug:string}', Article::class, 'GetIndividualArticle');`

```php
/*
 In `/controller/Article.php`
*/
namespace controller;

class Article {
  /*
    The dynamic parameters can be obtained adding them as parameters to our function.  
    If the route is static, no parameters will be sent
 */
  public function GetIndividualArticle(int $id, string $slug) {}
}

```


# Handling a `POST` request
To handle `POST` parameters, we will be using the `Request` class

```php
use lib\components\Request;
// `GetAll()` Will return an `stdClass` with every `$_SERVER` and `GET`/`POST` parameters
Request::GetAll();

// `Get()` will return a specific value inside of `$_SERVER` and `GET`/`POST` parameters
Request::Get(string $parameter)
```

