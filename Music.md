## Introduction

You can add music to your game! Note that music is loaded and managed by the game as a whole, rather than added to entities/scenes. This allows you to persist music across scenes. 

***

## load

```
spark.music:load(key, path)
```

**Description:**

Queues the music ready to be streamed.

**Arguments:**

* `String` key - used to reference the music later on
* `String` path - path to the file (relative to the `data/` directory)

***

## play

```
spark.music:play(key)
```

Plays the music (or resumes it, if it has previously been paused.)

**Arguments:**

* `String` key

***

## pause

```
spark.music:pause(key)
```

Pauses the music.

**Arguments:**

* `String` key

***

## stop

```
spark.music:stop(key)
```

Stops the music.

**Arguments:**

* `String` key
