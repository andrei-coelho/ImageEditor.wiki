## Filters methods

* [brightness()](#brightness)
> ##### _Increase or decrease image brightness_

* [grayscale()](#grayscale)
> ##### _Transform the image to grayscale_

* [negate()](#negate)
> ##### _Reverses all colors of the image._

--------------------------------------------------------------

## **brightness()**

```php
brightness(int $level, mixed $alias = false)
```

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
```php
grayscale(mixed $alias = false)
```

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
```php
negate(mixed $alias = false)
```

#### Description

Use this function to invert the colors of the image.

```php
BuildImage::
    from('images/turtle.jpg')
    ->negate()
    ->save(); 
```

![negate](https://user-images.githubusercontent.com/38328740/64309721-e748b000-cf73-11e9-9a3f-78adcdc890c1.png)
