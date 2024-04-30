## Creating an entity

There are two ways we can create an entity. One method is to create it directly from a scene variable, and another is using a scene name (if we do not have the variable to hand.)

### Directly on the scene

```
local entity = scene:createEntity(name)
```

**Arguments**

* `String` name (unique key identifier)


### Using a scene name

```
local entity = Entity.new(sceneName, name)
```

**Arguments**

* `String` scene name (unique key identifier)
* `String` name (unique key identifier)

***

## Destroying an entity

You can destroy an entity by calling the `destroy` method directly on the entity variable.

**Example**

```
player:destroy()
```

> [!NOTE]
> This will immediately stop any scripts that are attached to this entity.

***

## Props

You can create and manage props within your entities. 

> ⚠️ Your props can only be of type `String`, `Number`, or `Bool`. Tables are not currently accepted in props.


**Example**

```
local player = scene:createEntity("player")
player.props.health = 100
player.props.armour = 100
```

***

## Transform

You can directly modify an entity's position and rotation.

**Example**

```
-- Modify the player's position
player.x = 50
player.y = 120

-- Modify the player's rotation (in degrees clockwise)
player.rotation = 45
```

***

## Retrieving an entity

You can retrieve an entity from a scene to modify directly or store for later.

```
scene:getEntity(name)
```

**Arguments**

* `String` name (unique identifier)

***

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

***

## Scripts

### addScript

You can attach as many scripts as you want onto an entity.

```
entity:addScript(path)
```

**Arguments**

* `String` path (script path relative to the `data/` directory)

> ⚠️ Don't forget to include the `.lua` file extension in the script path.

> The script will not be run until the current script has finished processing (excluding any coroutines).

### entity

Within an entity's script file you can retrieve the current entity that it is attached to.

```
spark:entity()
```

