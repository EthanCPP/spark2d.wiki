## addTextComponent 

In order to apply a text to an entity (and therefore render it to the screen) we must instantiate and attach a `TextComponent`. 

> :bulb: You can attach as many text components as you want to an entity, each with their own local transforms!

```
entity:addTextComponent(key, file)
```

Adds a new text component to the entity.

**Arguments**

* `String` key (unique identifier)
* `String` path (to the font relative to the `data/` folder)

## getTextComponent

You can retrieve a specific text component from an entity and modify it directly (or store it for future use)

```
entity:getTextComponent(key)
```

**Arguments**

* `String` key (unique indentifier)

## Transforms

You can apply local transforms to a text component. These will be compounded against the parent entity's transform. You could also refer to these transforms as offsets.

**Example**

```
textComponent.x = 30
textComponent.y = -10
textComponent.rotation = 5
```

## setText

```
textComponent:setText(text)
```

Sets the text string of the text component.

## setCharacterSize

```
textComponent:setCharacterSize(size)
```

Sets the text size in pixels.

## setColour

```
textComponent:setColour(red, green, blue)
```

Sets the colour of the text in `r, g, b` format, with each argument ranging from `0` to `255`.

## setColourAlpha

```
textComponent:setColourAlpha(red, green, blue, alpha)
```

Sets the colour of the text with a transparency in `r, g, b` format, with each argument ranging from `0` to `255`

## setBold

```
textComponent:setBold(bool)
```

Sets the bold text style (`true`/`false`)

## setUnderlined

```
textComponent:setUnderlined(bool)
```

Sets the underlined text style (`true`/`false`)

## setItalic

```
textComponent:setItalic(bool)
```

Sets the italic text style (`true`/`false`)