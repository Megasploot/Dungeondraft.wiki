# Overview

The tool used to edit paths. Inherits from [Tool](https://github.com/Megasploot/Dungeondraft/wiki/Tool).

See [WorldUI](https://github.com/Megasploot/Dungeondraft/wiki/WorldUI).

Note, adding a point directly to the Pathway will not reflect visually the normal behavior to the user. Dungeondraft internally calls Global.World.UI.MarkPolyPoint() which adds a visual point where the mouse cursor is and then informs the Pathway of the changes.


Accessed by ```Global.Editor.Tools["PathTool"]```.

## Controls

Controls are UI elements that can be accessed by indexing Controls[id].


```gdscript
HSlider Controls["Width"]
```

Allows the user to adjust the future path width.

&nbsp;

```gdscript
HSlider Controls["Smoothness"]
```

Allows the user to adjust the future path smoothness.

&nbsp;

```gdscript
CheckButton Controls["BlockLight"]
```

Allows the user to adjust blocking light.

&nbsp;

```gdscript
OptionButton Controls["TransitionIn"]
```

Allows the user to adjust the start transition. Id 0 is None, Id 1 is Fade, Id 2 is Grow.

&nbsp;

```gdscript
OptionButton Controls["TransitionOut"]
```

Allows the user to adjust the end transition. Id 0 is None, Id 1 is Fade, Id 2 is Shrink.

&nbsp;
## Properties

```gdscript
Pathway ActivePath
```

Gets the current unfinished Pathway (path).

See [Pathway](https://github.com/Megasploot/Dungeondraft/wiki/Pathway).

&nbsp;

```gdscript
float Smoothness
```

Gets or sets the next path's smoothness.

&nbsp;

```gdscript
int ActiveLayer
```

Gets and sets whether the tool's layer.

&nbsp;

```gdscript
Texture Texture
```

Gets and sets the texture used for the next path drawn.

&nbsp;

```gdscript
float Width
```

Gets and sets the width used for the next path drawn.

&nbsp;

## Functions

```gdscript
void StartPath()
```

Create a new path with zero points and sets it as the ActivePath.

```gdscript
void Confirm()
```

Finishes any path started and closes loops if possible.

&nbsp;

```gdscript
void UpdatePath()
```

Updates the visuals of the current unfinished path.

&nbsp;

```gdscript
void SetFadeIn(bool value)
```

Marks future paths to fade in.

&nbsp;

```gdscript
void SetFadeOut(bool value)
```

Marks future paths to fade out.

&nbsp;

```gdscript
void SetTransitionIn(int value)
```

Sets the type of transition for the fade. 0 is disable, 1 is fade in, 2 is grow/shrink.

&nbsp;

```gdscript
void SetTransitionOut(int value)
```

Sets the type of transition for the fade. 0 is disable, 1 is fade in, 2 is grow/shrink.

&nbsp;

```gdscript
void SetBlockLight(bool value)
```

Updates whether the current unfinished path should block light.

&nbsp;