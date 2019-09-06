![image editor logo](https://user-images.githubusercontent.com/38328740/64390638-0733ae80-d01c-11e9-840d-2c7eede5d811.png)
[![Status](https://img.shields.io/badge/status-active-success.svg)]() 
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](/LICENSE)

ImageEditor is a php library for easily creating / editing images. It uses the GD library for file generation.

# Dependencies

* PHP 5.3 +
* [GD lib](https://www.php.net/manual/pt_BR/book.image.php)

# Usage

Using the library is very simple. Just include the autoload and you're done!

```php
require "ImageEditor/autoload.php";

use ImageEditor\EditImage as EditImage;
```
To edit and create images you need to use the `EditImage` class starting with the static method `from` and passing the image that will be used as a model.
```php
EditImage::from('images/zacarias.jpg') 
```
then use the functions that will be applied to the image and save it
```php
EditImage::from('images/zacarias.jpg')
->negate() // function
->save(); // save
```
* [Using functions](Using-functions)
> See how you can use functions

* [Actions methods](Actions-Methods)
> These are the methods like crop, resize, flip, etc...

* [Filters methods](Filters-Methods)
> These are the methods for changing image colors.

