# Overview

A Prop is a Dungeondraft asset instance of an object. See [Asset Instance](https://github.com/Megasploot/Dungeondraft/wiki/Asset-Instance).


## Properties

```gdscript
Sprite Sprite
```
Gets the Godot Sprite that displays the image of this Prop.

&nbsp;

```gdscript
Texture Texture
```
Gets the Texture of this Prop.

&nbsp;

```gdscript
bool BlockLight
```
Gets the flag that indicates if this object blocks light.

&nbsp;

## Functions

```gdscript
void SetCustomColor(Color color)
```
Sets the custom color. See [Color](https://docs.godotengine.org/en/stable/classes/class_color.html).

&nbsp;

```gdscript
Color GetCustomColor()
```
Gets the custom color. See [Color](https://docs.godotengine.org/en/stable/classes/class_color.html).

&nbsp;

```gdscript
bool HasCustomColor()
```

Returns true if the Prop can use custom colors.

&nbsp;

```gdscript
void SetBlockLight(bool value)
```

Sets whether or not this object will block light.

&nbsp;

