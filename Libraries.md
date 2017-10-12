## What are libraries?

Libraries are also classes as Controller & Model but they are not tightly connected with the framework. There are 2 types of libraries in DynaPort X framework.

1. System libraries
1. Non-system libraries

### System libraries

System libraries are located in the `system/libs` folder and are given the 2nd highest priority by the auto-load helper.

> The highest priority is being given to the core classes such as Controller, Model, etc.

It means, the auto-load helper will look at the system libraries folder first to find libraries that are required to create objects.

> This will happen only when they are lazy-loaded. Ex: `new Object();`

### Non-system libraries

These are application-related libraries that are located in the `application/libs` folder and are given the lowest priority when lazy-loading.

## Creating a library

Consider the following simple `Calculator` library.

```php
<?php

class Calculator {

    function add($val1,$val2){
        return $val1+$val2;
    }

    function subtract($val1,$val2){
        return $val1-$val2;
    }

    function multiply($val1,$val2){
        return $val1*$val2;
    }

    function divide($val1,$val2) {
        return $val1/$val2;
    }

}

?>
```

As you see, there are no special framework-specific formats to follow when creating libraries.

## Saving a library

Once the library is ready, you can save it inside the `application/libs` folder.

> Note: In DynaPort X, you can save libraries inside sub-folders as well. Ex: `application/libs/Calculations`

Let's assume you saved the calculator as `Calculator.php`.

## Loading a library

You can load a library within the controller as mentioned below.

```php
$this->load->library('library');
```

Following is an example of loading and using the previously mentioned Calculator library.

```php
<?php

class BlogPostsController extends Controller {

    public function public_index(){
        $this->load->library('Calculator');
        echo $this->library->Calculator->add(5,5);
        echo $this->library->Calculator->subtract(10,5);
    }

}

?>
```

Let's say you put the Calculator library inside the `application/libs/Calculations` folder. In that case it would be:

```php
$this->load->library('Calculations/Calculator');
```

> Note: You cannot lazy-load libraries that are inside sub-folders.

But still the method to use the particular library is the same:

```php
echo $this->library->Calculator->add(5,5);
```

## Loading system libraries

You can use lazy-loading to use system libraries.

```php
Redirect::go('blog/posts/123');
```

You can also use following method as well.

```php
$this->load->library('system/Redirect');
$this->library->Redirect->go('https://github.com');
```

> Note: The part `system/` is to indicate that you are loading a system library which resides inside the `system/libs` folder.

## Auto-loading libraries

Auto-loading libraries is the same as with models.

```php
<?php

class BlogPostsController extends Controller {

    public $libraries = array('Calculator','Library2','Library3');

    public function public_index(){
```