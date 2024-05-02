## addRectangleComponent

In order to apply a rectangle shape to an entity (and therefore render it to the screen) we must instantiate and attach a `RectangleComponent`. 

> :bulb: You can attach as many rectangle components as you want to an entity, each with their own local transforms!

```
entity:addRectangleComponent(key)
```

Adds a new rectangle component to the entity.

**Arguments**

* `String` key (unique identifier)

## getRectangleComponent

You can retrieve a specific rectangle component from an entity and modify it directly (or store it for future use)

```
entity:getRectangleComponent(key)
```

**Arguments**

* `String` key (unique indentifier)

## Transforms

You can apply local transforms to a rectangle component. These will be compounded against the parent entity's transform. You could also refer to these transforms as offsets.

**Example**

```
rectangleComponent.x = 30
rectangleComponent.y = -10
rectangleComponent.rotation = 5
```

## setSize

```
rectangleComponent:setSize(width, hieght)
```

Sets the width/height of the rectangle to the specified values in pixels.

## setColour

```
rectangleComponent:setColour(r, g, b)
```

Sets the fill colour of the rectangle component, with rgb values ranging from `0` to `255`

## setColourAlpha

```
rectangleComponent:setColourAlpha(r, g, b, a)
```

Sets the fill colour of the rectangle component with an alpha channel, with rgba values ranging from `0` to `255`

## setOutlineThickness

```
rectangleComponent:setOutlineThickness(thickness)
```

Sets the outline thickness of the rectangle component.

## setOutlineColour

```
rectangleComponent:setOutlineColour(r, g, b)
```

Sets the outline colour of the rectangle component, with rgb values ranging from `0` to `255`

## setOutlineColourAlpha

```
rectangleComponent:setOutlineColourAlpha(r, g, b, a)
```

Sets the outline colour of the rectangle component with alpha channel, with rgba values ranging from `0` to `255`

## setTexture

```
rectangleComponent:setTexture(path)
```

You can add a texture to rectangle shapes. Specify the path of the image to apply as the texture.