## Introduction

You can implement a lifecycle function in your scripts and Spark will call into them when necessary. 

> ⚠️ You cannot implement a lifecycle function more than once per script. For example - you cannot define `spark:update()` more than once in a script, as only the final definition will get called due to overriding.

***

## Generic

### update

Called once per frame.

```
function spark:update()
end
```

***

## Keyboard

### keypressed

Called when a keyboard key has been pressed (called once per press/stroke)

```
function spark:keypressed(code)
end
```

**Arguments**

* `Number` code (the keycode for the key that was pressed)

> The keycode is often compared an [enumerator](Keyboard#enumerators).

***

### keyreleased

Called when a keyboard key has been released (called once per release)

```
function spark:keyreleased(code)
end
```

**Arguments**

* `Number` code (the keycode for the key that was released)

> The keycode is often compared an [enumerator](Keyboard#enumerators).

***

## Mouse

### mousedown

Called on mouse button down.

```
function spark:mousedown(button)
end
```

**Arguments**

* `Number` button (the button code for the button that was pressed)

> The button code is often compared an [enumerator](Mouse#enumerators).

***

### mouseup

Called on mouse button up.

```
function spark:mouseup(button)
end
```

**Arguments**

* `Number` button (the button code for the button that was released)

> The button code is often compared an [enumerator](Mouse#enumerators).

***

### mousewheelmoved

Called on mouse wheel moved.

```
function spark:mousewheelmoved(direction)
end
```

**Arguments**

* `Number` direction (the direction the wheel was moved)

> The direction code is often compared an [enumerator](Mouse#enumerators).

***

### mousemoved

Called on mouse move.

```
function spark:mousemoved(x, y)
end
```

**Arguments**

* `Number` x (mouse position x)
* `Number` y (mouse position y)