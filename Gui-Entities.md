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

## Debug

To help position a [boundary](#boundaries) for your gui entity, you can enable debug for it. This will render a red rectangle around the boundary.

```
button.debug = true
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

**

## Boundaries

### Introduction

You can define the boundaries of a Gui entity for certain actions such as mouse events. You can view the boundary by enabling [debug](#debug) for the entity.

### setBoundarySize

```
guiEntity:setBoundarySize(width, height)
```

The above will set the dimensions of the boundary object.

### setBoundaryOffset

```
guiEntity:setBoundaryOffset(x, y)
```

By default the boundary will be set to `(0, 0)` - you can modify this.

### mouseover

If you want to check whether the mouse is currently over a gui entity (based on the boundary):

```
local isMouseOver = guiEntity.mouseover
```

### Button example

If you want to create a clickable button, for example:

```
-- Create a new Gui entity and set its position
local btn = scene:createGuiEntity("button")
btn.x = 100
btn.y = 100

-- Set the boundary size for the entity (the clickable area with coords relative to the entity's position)
btn:setBoundarySize(100, 40)

-- Add a new rectangle component to the button and set its size and colours
local buttonBg = btn:addRectangleComponent("button_bg")
buttonBg:setSize(100, 40)
buttonBg:setColour(120, 120, 120)
buttonBg:setOutlineThickness(2)
buttonBg:setOutlineColour(255, 0, 0)

-- Called when any mouse button is released
function spark:mouseup(button)
  -- Check if the button that was released was the left mouse button
  if button == spark.mouse.button.left then
    -- Check if our button Gui component has the mouse over it
    if btn.mouseover then
      -- Output to the console!
      print("Button clicked!")
    end
  end
end
```