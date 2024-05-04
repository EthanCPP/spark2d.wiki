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

## Z-Index (Draw order)

By default all entities will have a z-index of 0, this means there's no specific order in which they will be rendered onto the screen. The order in which they are instantiated is ignored by the renderer, so if draw order is of significance then you can edit an entity's `zindex` property accordingly.

```
player.zindex = 1
```

Higher `zindex` values will be drawn on top of entities with lower `zindex` values. You can use negative or positive values.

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

***

## Physics

### Colliders

For an entity to collide with anything we must first set the dimensions of the collider. You can view the collider by enabling [debug](#debug) for the entity.

```
entity:setColliderSize(width, height)
```

The above will set the dimensions of the collider object. For a platformer you would usually set this to be the dimensions of the main sprite.

```
entity:setColliderOffset(x, y)
```

By default the collider will be set to `(0, 0)` - you can modify this.

### Static

Setting an entity to static will prevent physics (ie gravity) from acting upon that entity. 

```
entity.static = true
```

### applyVelocity

You can apply a velocity to an entity.

```
entity:applyVelocity(x, y)
```

### Velocity

You can modify an entity's velocity properties directly

```
entity.vx = 0 -- set horizontal velocity to 0
entity.vy = 0 -- set vertical velocity to 0 
```

### Debug

You can show an entity's collider by enabling debug

```
entity.debug = true
```

### Solid

By default an entity will be solid, this means objects can collide with them. If you set this to false, objects can pass through it, but the collision will still be noted.

```
entity.solid = false
```

### checkCollision

You can check if a collision between one entity and another is occurring.

```
entity:checkCollision(otherEntity)
```

### checkCollisionKey

If you do not have the other entity's object stored, you can check a collision against a specific key

```
entity:checkCollisionKey(otherEntityKey)
```

### getColliders

You can get a table of all the ongoing colliders for an entity.

**Example:**

```
for key, collider in pairs(entity:getColliders()) do
  print("entity is colliding with " .. key)
  
  if collider.props.isLava then
    entity.props.dead = true
  end
end
```

