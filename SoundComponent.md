## addSoundComponent

Sounds must exist as a component within an entity. To do this we must instantiate and attach a `SoundComponent`. 

> :bulb: You can attach as many sound components as you want to an entity.

```
entity:addSoundComponent(key, file)
```

Adds a new sound component to the entity.

**Arguments**

* `String` key (unique identifier)
* `String` path (to the soundfile relative to the `data/` folder)

> [!NOTE]
> You can use either an `.ogg`, `.wav`, `.mp3`, or `.flac` file.

## getSoundComponent

You can retrieve a specific sound component from an entity and modify it directly (or store it for future use)

```
entity:getSoundComponent(key)
```

**Arguments**

* `String` key (unique indentifier)

## Volume

You can change the volume of a sound component. 

```
sound.volume = 60
```

> [!NOTE]
> The volume property is given as a range between 0 (mute) and 100 (full volume)

## play

```
sound:play()
```

Plays the sound.