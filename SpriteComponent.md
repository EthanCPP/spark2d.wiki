## Sprite components

### addSpriteComponent 

In order to apply a sprite to an entity (and therefore render it to the screen) we must instantiate and attach a `SpriteComponent`. 

> :bulb: You can attach as many sprite components as you want to an entity, each with their own local transforms!

```
entity:addSpriteComponent(key, file)
```

Adds a new sprite component to the entity.

**Arguments**

* `String` key (unique identifier)
* `String` path (to the sprite image relative to the `data/` folder)

### getSpriteComponent

You can retrieve a specific sprite component from an entity and modify it directly (or store it for future use)

```
entity:getSpriteComponent(key)
```

**Arguments**

* `String` key (unique indentifier)

### Transforms

You can apply local transforms to a sprite component. These will be compounded against the parent entity's transform. You could also refer to these transforms as offsets.

**Example**

```
spriteComponent.x = 30
spriteComponent.y = -10
spriteComponent.rotation = 5
```