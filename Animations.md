## Introduction

You can apply animations to a [SpriteComponent](SpriteComponent).

> [!NOTE]
> Rows and frames start at 0, so the first row is 0, the second is 1, etc. By default this is set to 0.

## setFrameDimensions

```
spriteComponent:setFrameDimensions(width, height)
```

Sets the dimensions of a single frame. 

## setRow

```
spriteComponent:setRow(row)
```

Sets the current row on the spritesheet. 

## setFrame

```
spriteComponent:setFrame(frame)
```

Sets the current frame on the spritesheet.

## setMinFrame

```
spriteComponent:setMinFrame(minFrame)
```

Sets the minimum frame that the playable animation can reach on the spritesheet.

## setMaxFrame

```
spriteComponent:setMaxFrame(maxFrame)
```

Sets the maximum frame that the playable animation can reach on the spritesheet.

> [!NOTE]
> This is automatically calculated when you call `setFrameDimensions`

## setFrameDuration

```
spriteComponent:setFrameDuration(time)
```

Sets the time in seconds that must elapse between frames during an animation's play state.

> [!NOTE]
> By default this is set to 0.5 seconds.

## playAnimation

```
spriteComponent:playAnimation()
```

Plays the animation.

## pauseAnimation

```
spriteComponent:pauseAnimation()
```

Pauses the animation.

## setMaxIterations

```
spriteComponent:setMaxIterations(maxIterations)
```

Sets the maximum number of times the animation will play before it automatically stops.

> [!NOTE]
> By default this is set to 0 (infinite)

## setAnimationFunction

```
spriteComponent:setAnimationFunction(function)
```

Sets the animation function. This can be either of:

### forward 

```
spark.animation.forward
```

The animation plays from left to right, and then snaps back to the first item.

### reverse

```
spark.animation.reverse
```

The animation plays from right to left, and then snaps back to the last item.

### boomerang

```
spark.animation.boomerang
```

The animation plays from left to right, and then right to left.