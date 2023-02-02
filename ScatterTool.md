# Overview

The tool used to scatter objects. Inherits from [Tool](https://github.com/Megasploot/Dungeondraft/wiki/Tool).

Accessed by ```Global.Editor.Tools["ScatterTool"]```.

## Controls

Controls are UI elements that can be accessed by indexing Controls[id].


```gdscript
RangeSlider Controls["Rotation"]
```

Allows the user to adjust the range of random rotation.

&nbsp;

```gdscript
RangeSlider Controls["Scale"]
```

Allows the user to adjust the range of random scaling.

&nbsp;

```gdscript
HSlider Controls["Spread"]
```

Allows the user to adjust how far apart to spread the objects.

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
void PromoteCustomColor()
```

Updates the Preview with any changes in custom color.

&nbsp;