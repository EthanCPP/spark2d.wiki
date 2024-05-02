## addCircleComponent

In order to apply a circle shape to an entity (and therefore render it to the screen) we must instantiate and attach a `CircleComponent`. 

> :bulb: You can attach as many circle components as you want to an entity, each with their own local transforms!

```
entity:addCircleComponent(key)
```

Adds a new circle component to the entity.

**Arguments**

* `String` key (unique identifier)

## getCircleComponent

You can retrieve a specific circle component from an entity and modify it directly (or store it for future use)

```
entity:getCircleComponent(key)
```

**Arguments**

* `String` key (unique indentifier)

## Transforms

You can apply local transforms to a circle component. These will be compounded against the parent entity's transform. You could also refer to these transforms as offsets.

**Example**

```
circleComponent.x = 30
circleComponent.y = -10
circleComponent.rotation = 5
```

## setRadius

```
circleComponent:setRadius(radius)
```

Sets the radius of the circle to the specified value in pixels.

## setColour

```
circleComponent:setColour(r, g, b)
```

Sets the fill colour of the circle component, with rgb values ranging from `0` to `255`

## setColourAlpha

```
circleComponent:setColourAlpha(r, g, b, a)
```

Sets the fill colour of the circle component with an alpha channel, with rgba values ranging from `0` to `255`

## setOutlineThickness

```
circleComponent:setOutlineThickness(thickness)
```

Sets the outline thickness of the circle component.

## setOutlineColour

```
circleComponent:setOutlineColour(r, g, b)
```

Sets the outline colour of the circle component, with rgb values ranging from `0` to `255`

## setOutlineColourAlpha

```
circleComponent:setOutlineColourAlpha(r, g, b, a)
```

Sets the outline colour of the circle component with alpha channel, with rgba values ranging from `0` to `255`

## setTexture

```
circleComponent:setTexture(path)
```

You can add a texture to circle shapes. Specify the path of the image to apply as the texture.