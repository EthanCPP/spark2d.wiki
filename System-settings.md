# Window settings

> :warning: If you are changing the window settings outside of the config file you must run the `spark:regenerateWindow()` function to apply the changes.

## setWindowSize

```
spark:setWindowSize(width, height)
```
Sets the window width and height.

**Arguments**
* `Number` width
* `Number` height


***

## setWindowTitle

```
spark:setWindowTitle(title)
```
Sets the window title

**Arguments**
* `String` title


***

## setFramerateLimit

```
spark:setFramerateLimit(limit)
```
Sets the frame refresh rate upper limit.

**Arguments**
* `Number` limit (leave 0 for no limit)

***

### regenerateWindow
```
spark:regenerateWindow()
```
Re-creates the window with the applied settings. You must run this if you modify the window settings outside of the config file.