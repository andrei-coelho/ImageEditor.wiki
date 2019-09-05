![Image Builder Logo](https://user-images.githubusercontent.com/38328740/64267879-85555f80-cf0d-11e9-8fff-2e1502208464.png)
[![Status](https://img.shields.io/badge/status-active-success.svg)]() 
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](/LICENSE)

ImageBuilder is a php library for easily creating / editing images. It uses the GD library for file generation.

# Dependencies

* PHP 5+
* [GD lib](https://www.php.net/manual/pt_BR/book.image.php)

# Usage

Using the library is very simple. Just include the autoload and you're done!

```php
require "ImageBuilder/autoload.php";

use ImageBuilder\BuildImage as BuildImage;
```
To edit and create images you need to use the BuildImage class starting with the static method from and passing the image that will be used as a model.
```php
BuildImage::from('images/zacarias.jpg') 
```
then use the functions that will be applied to the image and save it
```php
BuildImage::from('images/zacarias.jpg')
->negate() // function
->save(); // save
```
* [Using functions](Using-functions)
> See how you can use functions

* [Actions methods](Actions-Methods)
> These are the methods like crop, resize, flip, etc...

* [Filters methods](Filters-Methods)
> These are the methods for changing image colors.

