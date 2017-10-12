The Cookie library of DynaPort X is there to help you manage cookies easily.

## Save a cookie

You can set a cookie as shown on the the following example.

> Note: Only the key and the value is mandatory.

```php
<?php

class BlogPostsController extends Controller {

    function public_index(){

        // Simple
        Cookie::set('sessionId','abcd1234');

        // Define the expiry date/time
        Cookie::set('sessionId','abcd1234',time()+3600);

        // Define the path
        Cookie::set('sessionId','abcd1234',time()+3600,'/');

        // Define the domain name
        Cookie::set('sessionId','abcd1234',time()+3600,'.dynamiccodes.com');

        // Cookie must be transmitted over HTTPS (SSL) connection
        Cookie::set('sessionId','abcd1234',time()+3600,'.dynamiccodes.com',true);

        // Cookie must be transmitted over HTTP protocol
        Cookie::set('sessionId','abcd1234',time()+3600,'.dynamiccodes.com',true,true);

    }

}

?>
```

## Get a cookie

Following is how you can retrieve a cookie.

```php
<?php

class BlogPostsController extends Controller {

    function public_index(){

        echo Cookie::get('sessionId');

    }

}

?>
```

## Delete a cookie

Following is how you can delete a cookie.

```php
<?php

class BlogPostsController extends Controller {

    function public_index(){

        // Simple delete
        Cookie::delete('sessionId');

        // Define the path
        Cookie::delete('sessionId','/');

        // Define the domain name
        Cookie::delete('sessionId','/','.dynamiccodes.com');

    }

}

?>
```