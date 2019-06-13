## What is a view?

A view is simply a web page, or a page fragment, like a header, footer, sidebar, etc. In fact, views can flexibly be embedded within other views (within other views, etc., etc.) if you need this type of hierarchy.

Views are never called directly, they must be loaded by a [controller](https://github.com/pnm1231/DynaPort-X/wiki/Controllers). Remember that in an MVC framework, the Controller acts as the traffic cop, so it is responsible for fetching a particular view. If you have not read the Controllers page you should do so before continuing.

Using the example controller you created in the controller page, let's add a view to it.

## Creating a view

Using your text editor, create a file called `welcome.php`, and put this in it:

```html
<html>
<head>
<title>My Blog</title>
</head>
<body>
<h1>Welcome to my Blog!</h1>
</body>
</html>
```

Then save the file in your views folder which is: `application/modules/blog/views`.

## Loading a View

To load a particular view file you will use the following function:

```php
$this->view->render('module/view');
```

Where `module` is the name of the module and `view` is the name of your view file.

> Note: The .php file extension must not be specified

Now, open the controller file you made earlier called posts.php, and replace the `Hello World!` echo statement with the view loading function:

```php
<?php

class BlogPostsController extends Controller {

    public function public_index(){
        $this->view->render('blog/welcome');
    }

}

?>
```

## Load views in the same module

If the view is in the same module as in the controller, you can load it without mentioning the module name as the following example.

```php
$this->view->render('welcome');
```

> Note: When the module name when is not specified, DynaPort X will look for the view inside the current module.

## Loading multiple views

DynaPort X will handle multiple calls to `$this->view->render` from within a controller without an issue. If more than one call happens they will be appended together. For example, you may wish to have a header view, a menu view, a content view, and a footer view. That might look something like this:

```php
<?php

class BlogPostsController extends Controller {

    public function public_index(){
        $this->view->render('common/header');
        $this->view->render('user/menu');
        $this->view->render('content'); /* as in 'blog/content' */
        $this->view->render('common/footer');
    }

}

?>
```

## Passing data to views

Data is passed from the controller to the view by adding them to View object's `data` variable. Here is an example:

```php
<?php

class BlogPostsController extends Controller {

    public function public_index(){
        $this->view->data['userName'] = 'Le Person';
        $this->view->data['tags'] = array('tech','news','gadgets');
        $this->view->render('blog/welcome');
    }

}

?>
```

And within the view, they can be called as this:

```html
<html>
<head>
<title>My Blog</title>
</head>
<body>

<h1>Welcome to my Blog!</h1>

<h2>Hello <?php echo $userName; ?></h2>

<!-- arrays -->
<ul id="tags">
<?php foreach($tags AS $tag){ ?>

     <li><?php echo $tag ?></li>

<?php } ?>
</ul>

</body>
</html>
```