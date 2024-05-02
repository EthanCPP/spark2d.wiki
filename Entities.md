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

**

## Physics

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