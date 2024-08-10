# What is a helper function?
A helper function is a function that can be called from a view.

# Types of helper functions

## Global helper functions
Functions which are available in every single file even if is not explicitly said.

This functions can be created in `/helpers/global.php`

## Calling a helper function 

```php
/*
 `/controllers/Users.php`
*/
/*
 The third parameter when returning a view specifies the files containing `helpers` for
 this specific route
*/
return View::Render('test', [ 'user_list' => $result ], ['user_list']);
```

```php
/*
 `/views/test.phtml`
*/
<ul><?=ResultToList($user_list)?></ul>
```

```php
/*
 `/helpers/user_list.php`
*/
function ResultToList($user_list):string {
  ...
}
```