# Using Functions

Before using the functions it is necessary to build the image using the class `BuildImage` and the `from()` method.

```php
BuildImage::from('my_image.jpg')
```
This method will generate a copy of the model image to be manipulated by other functions.

**_alias_**

You can set an alias for the image like that

```php
BuildImage::from('my_image.jpg', 'my_alias')
```
The alias is used to not repeat names in copies and to get a specific image for manipulation.

When you do not define alias, it will be defined with an array index ... like `[0,1,2, ...]`

You can see more about alias in [copy()](Actions-Methods#copy) function of the actions methods page

**_about functions_**

Functions may require 1 or no parameters, but they all have the alias option except `use()` and `copy()` functions. 

When the image alias is not set, the function will execute on all copies of the created images.

All functions can be called by the `use()` function. Obviously the `use()` function cannot be called by itself.

**_recommendations_**

If you need to use the copy function, use it before any other. But feel free to use the other functions as you see fit.


----------------------------------------------

* [Actions methods](Actions-Methods)
> These are the methods like crop, resize, flip, etc...

* [Filters methods](Filters-Methods)
> These are the methods for changing image colors.
