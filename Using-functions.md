# Functions

Before using the functions it is necessary to build the image using the `from()` method.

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

You can see more about alias in [copy()](#copy) function

**_about functions_**

Functions may require 1 or no parameters, but they all have the alias option except `use()` and `copy()` functions. 

When the image alias is not set, the function will execute on all copies of the created images.

All functions can be called by the `use()` function. Obviously the `use()` function cannot be called by itself.

**_recommendations_**

If you need to use the copy function, use it before any other. But feel free to use the other functions as you see fit.

## Actions methods

* [copy()](#copy)
> ##### _Create more copies for manipulation_

* [path()](#path)
> ##### _Set path where image will be saved_

* [resize()](#resize)
> ##### _Resize the image_

* [crop()](#crop)
> ##### _Crop the image_

* [flip()](#flip)
> ##### _Flip the image_

* [use()](#use)
> ##### _Use any function on any image_

## Filters methods

* [brightness()](#brightness)
> ##### _Increase or decrease image brightness_

* [grayscale()](#grayscale)
> ##### _Transform the image to grayscale_

* [negate()](#negate)
> ##### _Reverses all colors of the image._
------------------------------------------------------
## **copy()**

`->copy(mixed $value)`

#### Description

This function will generate new copies based on the model image. This function accepts only integers greater than 0 or matrix.

By using integers, you are defining how many copies the function should generate. Like this:

```php
BuildImage::from('images/zacarias.jpg')->copy(3)->save()
```
In this example the script is generating four images. The first was generated with `from()` and the others with `copy()`

By using arrays, you are defining how many copies the function should generate and yours alias. Like this:

```php
BuildImage::from('images/zacarias.jpg', 'alias0')->copy(['alias1', 'alias2', 'alias3'])->save()
```
In the first example, you have alias like this: `[0,1,2,3]`

In the second example, the script is generating four images too. But in this cases, you have alias on strings. Like this:

`['alias0', 'alias1', 'alias2', 'alias3']`

------------------------------------------------------
## **path()**

`->path(string $path, mixed $alias = false)`

#### Description

This function sets the path, file name and extension to be saved.

When this function is not used, the file will be saved to the same path as the model image.

If you are using an image from a URL, this function is required.

#### Example
```php
BuildImage::from('images/zacarias.jpg')->path('other_path/zac.png')->save()
```
In this example the **path** function will save the image to `other_path/`, file name will be `zac` and its extension will be `.png`

------------------------------------------------------
## **resize()**

```php
->resize(string $size, mixed $alias = false)
```

#### Description

This function resize image using string commands.

The commands is simple:

`'WxH'` where **W** is a **width** value and **H** is a **height** value. You can use a integer number in this values or symbols.

#### Integers

Integers will have the value in pixels. Therefore, if you use `'300x200'`, the value will be `width: 300px` and `height: 200px`.

#### Sybols

You have 2 options for symbols: `*` or `_`

The symbol `*` means that the width or height will be proportional to the value (W or H) and the structure of the image.

The symbol `_` means that the height or width will be the 100% value of the image.

#### Example

This image have a `400x543px`.

![rabbit_0](https://user-images.githubusercontent.com/38328740/64309731-eca5fa80-cf73-11e9-8a77-6c1768514d04.png)

Using this code:

```php
BuildImage::
    from('rabbit.png') 
    ->resize('200x*')  // string commands 
    ->save();
```
the image will be 200x271px because this is the proportion of the model image. Look:

![rabbit_200](https://user-images.githubusercontent.com/38328740/64309735-ee6fbe00-cf73-11e9-85f2-a986bf5574e0.png)

------------------------------------------------------

## **crop()**

`->crop(string $values, mixed $alias = false)`

#### Description

This function crop image using string commands.

The commands is this:

`'posx posy WxH'` where **W** is a **width** value and **H** is a **height** value. You can use a integer number in this values or symbols. 

(_See more about symbols in [resize()](#resize)_) 

The **posx posy** is the position of the marker that will crop the image. 

The **posx** can be a integer or a string (`left` or `center` or `right`) and **posy** can be a integer or a string (`top` or `center` or `bottom`)

The following table illustrates all possible combinations using string:

||||
| ------------- |:-------------:| ------------:|
| left top      | center top    | right top    |
| left center   | center center | right center |
| left bottom   | center bottom | right bottom |

When the integer is used in posx it behaves like a margin-left. Equating the integer is used in posy it behaves like a margin-top. See the image below with the code example:

```php
    ->crop('20 10 230x150')  
     //  posx posy  WxH
```

![crop](https://user-images.githubusercontent.com/38328740/64309712-df890b80-cf73-11e9-8895-4a290c2cf795.jpg)

You can also combine string with numbers. Example:

```php
    ->crop('left 10 230x150')  
     //  posx posy  WxH
```

#### Example

![crop_2](https://user-images.githubusercontent.com/38328740/64309714-e0ba3880-cf73-11e9-866a-2a2b7045fad7.jpg)

This code acts on the image as follows:

```php
BuildImage::
    from('images/turtle.jpg', 'cropped')
    ->crop('center top 246x139')       
    ->save();        
```
![crop_3](https://user-images.githubusercontent.com/38328740/64309715-e1eb6580-cf73-11e9-808a-626b6bd02c7d.jpg)

And result will be:

![crop_4](https://user-images.githubusercontent.com/38328740/64309717-e31c9280-cf73-11e9-81e5-5341853f889e.jpg)

--------------------------------------------------------

## **flip()**

`->flip(string $flip, mixed $alias = false)`

#### Description

This function flips the image using string commands.

The commands can be 'horizontal', 'vertical' or 'both'.

#### Example

```php
BuildImage::
    from('images/turtle.jpg')
    ->flip('both')       
    ->save();                 
```
![flip](https://user-images.githubusercontent.com/38328740/64309852-532b1880-cf74-11e9-9640-84082e7ac7ff.png)

-----------------------------------------------------

## **use()**

`->use(string $method, array $vars)`

#### Description

This function will help make the code more cohesive and work with more than one image at a time.

#### Example

Imagine you have 5 copies, and they all need to be saved in different directories. Could you do this:

```php
BuildImage::
    from('images/turtle.jpg', 'img1')
    ->copy(['img2', 'img3', 'img4', 'img5'])
    ->path('path1/turtle_copy.jpg'. 'img1') // path diferent
    ->path('path2/turtle_copy.jpg', 'img2') // path diferent
    ->path('path3/turtle_copy.jpg', 'img3') // path diferent
    ->path('path4/turtle_copy.jpg', 'img4') // path diferent
    ->path('path5/turtle_copy.jpg', 'img5') // path diferent
    ->flip('horizontal')       
    ->save();
```

Or this:

```php
BuildImage::
    from('images/turtle.jpg', 'img1')
    ->copy(['img2', 'img3', 'img4', 'img5'])
    ->use('path', [
        'img1' => 'path1/turtle_copy.jpg',
        'img2' => 'path2/turtle_copy.jpg',
        'img3' => 'path3/turtle_copy.jpg',
        'img4' => 'path4/turtle_copy.jpg',
        'img5' => 'path5/turtle_copy.jpg'
    ])
    ->flip('horizontal')       
    ->save();
```
Both options have the same performance.

----------------------------------------------

## **brightness()**

`->brightness(int $level, $alias = false)`

#### Description

Use this function to changes the brightness of the image. For this, you need set the level of brightness.

This level has a range `-255` to `255`. The bigger the clearer. The smaller the darker.

#### Example

```php
BuildImage::
    from('images/turtle.jpg', 'img1')
    ->brightness(-100)
    ->save(); 
```
![dark](https://user-images.githubusercontent.com/38328740/64309719-e44dbf80-cf73-11e9-8cae-e5ac406ebf36.png)

--------------------------------------------------------------

## **grayscale()**

`->grayscale($alias = false)`

#### Description

Use this function to transform image in grayscale.

#### Example

```php
BuildImage::
    from('images/turtle.jpg')
    ->grayscale()
    ->save(); 
```

![pb](https://user-images.githubusercontent.com/38328740/64309724-e9127380-cf73-11e9-9a4e-2539c4136626.png)

-----------------------------------------------------------

## **negate()**

`->negate($alias = false)`

#### Description

Use this function to invert the colors of the image.

```php
BuildImage::
    from('images/turtle.jpg')
    ->negate()
    ->save(); 
```

![negate](https://user-images.githubusercontent.com/38328740/64309721-e748b000-cf73-11e9-9a3f-78adcdc890c1.png)
