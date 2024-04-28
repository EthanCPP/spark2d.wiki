## Delta Time
```
spark.time.delta
```

> * :bulb: Delta time is the time difference between the 2 most recently completed frames. It gives us an insight into the game's FPS and is often used as a multiplier when dealing with movement.

Consider a ball that moves 1 pixel to the left on every frame. For a machine running the game at 120 FPS the ball would have moved 120 pixels in 1 second. However, play the game on another machine that is only capable of running at 60 FPS, the ball would only have moved 60 pixels in 1 second. This will give the appearence that the ball is faster on the first machine and slower on the second machine.

A better practice would be to multiply the movement by the current delta time (remember, this changes every frame to keep up with the game's performance). 

Instead of writing:
```
function spark:update()
    entity.x = entity.x + 1
end
```

We want to factor in delta time (bear in mind this is in **milliseconds** so we will want to adjust our movement speed accordingly
```
function spark:update()
    entity.x = entity.x + (100 * spark.time.delta)
end
```

***

## Wait
```
spark.time:wait(coroutine, time)
```

Pauses the given coroutine for the specified number of seconds.

**Arguments**
* `Function` coroutine
* `Number` time (in seconds)

> :bulb: The wait function can only be used inside of a coroutine. The reason being is that Lua is single-threaded, so if we were to run a sleep function outside of a coroutine our entire application will cease up.

**Usage example:**
```
c = coroutine.wrap(function()
    print("I am about to pause for 5 seconds.")

    spark.time:wait(c, 5)

    print("I'm back!")
end)

c()
```

> :bulb: Don't forget to trigger the coroutine with `c()`!