The Hash library of DynaPort X can be used to generate hash values from scripts. It is highly usable for hashing passwords.

In `application/config/global.php` you can specify a global hashing [salt](http://en.wikipedia.org/wiki/Salt_%28cryptography%29) to be used for this by default.

```php
<?php

class BlogPostsController extends Controller {

    function public_index(){

        $password = Hash::create('MyAwesomePassword');

    }

}

?>
```

You can also use separate salt values individually.

```php
<?php

class BlogPostsController extends Controller {

    function public_index(){

        $password = Hash::create('MyAwesomePassword','DifferntSalt');

    }

}

?>
```