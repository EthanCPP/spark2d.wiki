# Introduction

You may create a `config.lua` file in your base `scripts/` directory. This file is optional, but it will be loaded before the window is created. This allows you to set window properties such as title, width, and height. See [window settings](System-settings#window-settings) for more information.

# Preloading

When a component (for example a sprite component) is instantiated onto your scene, Spark2d's resource manager will first check to see if the resource (in this case a texture file) has previously been used. If it has not, it will load it in from the specified file. 

For smaller textures the realtime loading process will have no noticable impact, but if you're instantiating elements with new resources frequently (or the resources are larger files like music) then this can cause your game to have lag spikes as the resource is loaded into memory.

To circumvent this issue, you may choose to preload these resources. You can do this in your config file.

## Textures
```
spark:preloadTexture(path)
```

The above will preload the specified texture file into memory for faster access during your game.

## Fonts
```
spark:preloadFont(path)
```

The above will preload the specified font file into memory for faster access during your game.

## Sounds
```
spark:preloadSound(path)
```

The above will preload the specified sound file into memory for faster access during your game.

## Physics

### setGravity
```
spark:setGravity(x, y)
```

Sets the gravitational acceleration.