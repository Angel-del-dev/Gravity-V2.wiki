# Location
Every view must be located in `/views/`
# Relevant information
In `Gravity2 0.0.1.alpha1` the file extension can only be `phtml`, as the view can contain both html and php

# Accessing variables from the controller

```php
  // `/controllers/ShowView.php`
  return View::Render('showview', [ 'greet' => 'Welcome to my blog' ]);
```

```php
/*
 `/views/showview.phtml`
*/
<h1><?=$greet?></h1>
```