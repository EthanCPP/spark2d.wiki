## addSpriteComponent 

In order to apply a sprite to an entity (and therefore render it to the screen) we must instantiate and attach a `SpriteComponent`. 

> :bulb: You can attach as many sprite components as you want to an entity, each with their own local transforms!

```
entity:addSpriteComponent(key, file)
```

Adds a new sprite component to the entity.

**Arguments**

* `String` key (unique identifier)
* `String` path (to the sprite image relative to the `data/` folder)

***

## getSpriteComponent

You can retrieve a specific sprite component from an entity and modify it directly (or store it for future use)

```
entity:getSpriteComponent(key)
```

**Arguments**

* `String` key (unique indentifier)

***

## Transforms

You can apply local transforms to a sprite component. These will be compounded against the parent entity's transform. You could also refer to these transforms as offsets.

**Example**

```
spriteComponent.x = 30
spriteComponent.y = -10
spriteComponent.rotation = 5
```

***

## getSize

Returns a table containing `width` and `height` keys with values relating to the dimensions of the sprite.

```
local width = spriteComponent:getSize().width
local height = spriteComponent:getSize().height
```

***

## setOrigin

Allows you to set the origin of the sprite. By default this is `0, 0`.

```
spriteComponent:setOrigin(x, y)
```

***

## getOrigin

Returns a table containing `x` and `y` keys with values relating to the origin of the sprite.

```
local originX = spriteComponent:getOrigin().x
local originY = spriteComponent:getOrigin().y
```

## Animations

For animations see (the dedicated Animations page)[Animations]

