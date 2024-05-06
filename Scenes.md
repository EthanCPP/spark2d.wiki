# Scenes

We can structure our game into a scene - there must always be a scene running: we will not be able to draw anything onto the screen without one.

## Creating a scene

**Example**
```
local scene = Scene.new("level1")
```

**Arguments**

The scene instantiator takes 1 argument.

* `String` name (unique)

***

## Running a scene

> Always remember to start your scene otherwise nothing will appear on the sceen.

```
scene:start()
```

> :bulb: We can run this function on any scene to switch to that scene.

***

## Getting a scene

You can retrieve any scene that has been created with

```
spark:getScene(key)
```

**Example:**

If you want to switch to a different scene, but you do not already have that scene stored as a variable, you may do the following:

```
local level2 = scene:getScene("level2")
level2:start()
```

***

## Scene props

You can apply props to scenes and retrieve/modify them at any point during the game. Props can be of the form `bool`, `string`, `number`.

> [!NOTE]
> Adding tables to props is not yet supported.

```
local scene = spark:getScene("game")
scene.props.alive = true
scene.props.score = 5
scene.props.state = "Playing"
```