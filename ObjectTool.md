# Overview

The tool used to edit objects. Inherits from [Tool](https://github.com/Megasploot/Dungeondraft/wiki/Tool).

Accessed by ```Global.Editor.Tools["ObjectTool"]```.

## Controls

Controls are UI elements that can be accessed by indexing Controls[id].


```gdscript
HSlider Controls["Rotation"]
```

Allows the user to adjust the object rotation.

&nbsp;

```gdscript
HSlider Controls["Scale"]
```

Allows the user to adjust the object scaling.

&nbsp;

## Properties

```gdscript
Prop Preview
```

Gets the preview Prop. This is the object that follows the user's cursor before it is actually placed. Call confirm to force it to place.

See [Prop](https://github.com/Megasploot/Dungeondraft/wiki/Prop).

&nbsp;

```gdscript
int ActiveLayer
```

Gets and sets whether the tool's layer.

&nbsp;

```gdscript
bool Shadow
```

Gets and sets whether the tool will place objects with shadows.

&nbsp;

```gdscript
bool BlockLight
```

Gets and sets whether the tool will place objects that block light.

&nbsp;

## Functions

```gdscript
void Confirm()
```

Makes real the preview and cycles to a new Preview. Call this method to make the Preview a real object.

&nbsp;

```gdscript
void PromoteCustomColor()
```

Updates the Preview with any changes in custom color.

&nbsp;