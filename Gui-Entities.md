## Creating a GUI entity

There are two ways we can create a GUI entity. One method is to create it directly from a scene variable, and another is using a scene name (if we do not have the variable to hand.)

### Directly on the scene

```
local guiEntity = scene:createGuiEntity(name)
```

**Arguments**

* `String` name (unique key identifier)


### Using a scene name

```
local guiEntity = GuiEntity.new(sceneName, name)
```

**Arguments**

* `String` scene name (unique key identifier)
* `String` name (unique key identifier)

***

## Destroying a gui entity

You can destroy a gui entity by calling the `destroy` method directly on the gui entity variable.

**Example**

```
score:destroy()
```

***

## Z-Index (Draw order)

By default all gui entities will have a z-index of 0, this means there's no specific order in which they will be rendered onto the screen. The order in which they are instantiated is ignored by the renderer, so if draw order is of significance then you can edit a gui entity's `zindex` property accordingly.

```
logo.zindex = 1
```

Higher `zindex` values will be drawn on top of gui entities with lower `zindex` values. You can use negative or positive values.

***

## Transform

You can directly modify a gui entity's position and rotation.

**Example**

```
-- Modify the logo's position
logo.x = 50
logo.y = 120

-- Modify the logo's rotation (in degrees clockwise)
logo.rotation = 45
```

***

## Retrieving a gui entity

You can retrieve a gui entity from a scene to modify directly or store for later.

```
scene:getGuiEntity(name)
```

**Arguments**

* `String` name (unique identifier)



