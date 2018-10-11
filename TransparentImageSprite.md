All properties, methods, events are same with built-in component `ImageSprite`, except for the following ones:

## Properties

* AA_PlaceHolder
  * type: component type `Ball`
* IgnoreColor
  * type: color
* IgnoreTolerance
  * type: non-negative integer

## Usage

1. Place holder needs to be set

![image](https://user-images.githubusercontent.com/22613139/41246381-7ba4fb86-6ddd-11e8-964f-a58f7027f86d.png)

2. Set up properties in the place holder component's list
3. Set a ignore color & tolerance to TransparentImageSprite
4. Use it as normal!

## About the tolerance

Difference values of the colors are calculated with the followiong method:

* if alpha values are both 0, difference value will always be 0
* else Difference value = Max(red-diff, green-diff, blue-diff)

## Sample

(.gif file: 220k)

![animation](https://user-images.githubusercontent.com/22613139/41249101-a9d36ca6-6de5-11e8-8d93-bd5ef5694b7a.gif)
