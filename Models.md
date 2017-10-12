## What is a model?

Models are PHP classes that are designed to work with information in your database. For example, let's say you use DynaPort X to manage a blog. You might have a model class that contains functions to insert, update, and retrieve your blog data. Here is an example of what such a model class might look like:

```php
<?php

class BlogPostsModel extends Model {
    
    function get(){
        return $this->db->
                select()->
                from('posts')->
                fetch();
    }
    
    function create($title,$content){
        return $this->db->
                insert('posts')->
                set('p_title',$title)->
                set('p_content',$content)->
                set('p_time',time())->
                run();
    }
    
    function update($id,$title,$content){
        return $this->db->
                update('posts')->
                set('p_title',$title)->
                set('p_content',$content)->
                where('p_id',$id)->
                run();
    }
    
    function delete($id) {
        return $this->db->
                delete('posts')->
                where('p_id',$id)->
                run();
    }

}

?>
```

## Creating a model

The basic prototype for a model class is this:

```php
<?php

class ModuleModelModel extends Model {

}

?>
```

## Naming a model

Consider the following abbreviations.

```
A - Module Name
B - Model Name
```

Now the class naming method is: `ABModel`.

For an example consider the module name is `blog` and the model name is `posts`. In that case the class name is: `BlogPostsModel`.

> Important: Camel case naming convention must be followed.

## Saving a model

In a modularized app of DynaPort X, every module can have its own controllers, models and views. The folder structure of that would be as follows.

```
application/
            modules/
                     blog/
                          controllers/
                          models/
                          views/
```

If you consider the previous abbreviation the file name of the class should be `a.php`.

As of the previous example, it should be: `posts.php` and must be saved inside the `application/modules/blog/models` folder.

## Loading a model

Your models will typically be loaded and called from within your [controller](https://github.com/pnm1231/DynaPort-X/wiki/Controllers) functions. To load a model you will use the following function:

```php
$this->load->model('module/model');
```

Once loaded, you can access your model functions using an object with the same name as your model name:

```php
$this->load->model('blog/posts');

$this->model->posts->delete(123);
``` 

Here is an example of a controller that loads a model an prints out the result:

```php
<?php

class BlogPostsController extends Controller {

    function public_index(){
        $this->load->model('blog/posts');

        $posts = $this->model->posts->get();

        print_r($posts);
    }

}

?>
```

## Auto-loading models

There are occasions where some controllers always need their models to be loaded. In that case, you can use the parent variable `$models` as shown in the following example:

```php
<?php

class BlogPostsController extends Controller {

    public $models = array('blog/posts','another/model');

    function __construct(){
    ...
```