# Overview

World is the class where information about the map itself is contained stored.

## Properties

```gdscript
String Title
```

Gets the map title.

&nbsp;

```gdscript
int Width
```

Gets the width of the map in tiles.

&nbsp;

```gdscript
int Height
```

Gets the height of the map in tiles.

&nbsp;

```gdscript
int GridSize
```

Gets the size in pixels of a grid unit. By default, unchanged from 256.

&nbsp;

```gdscript
int TileSize
```

Gets the size in pixels of a tile texture. By default, unchanged from 256.

&nbsp;

```gdscript
Vector2 Dimensions
```

Gets the width and height of the map in tiles.

&nbsp;

```gdscript
Vector2 WoxelDimensions
```

Gets the width and height of the map in pixels. These are world pixels, not the final exported pixels.

&nbsp;

```gdscript
Rect2 WorldRect
```

Gets a Rect2 of the map in world space. One unit in world space is equivalent to the world pixels.

&nbsp;

```gdscript
Vector2 GridCellSize
```

Gets a Vector2 of the grid size.

&nbsp;


```gdscript
int CurrentLevelId
```

Get the current map level number.

&nbsp;

## Functions

```gdscript
Level GetLevelByID(int id)
```
Returns the [Level](https://github.com/Megasploot/Dungeondraft/wiki/Level) data of Level number id. The starting level is usually 0.

&nbsp;

```gdscript
Node GetNodeByID(int id)
```
Returns an [Asset Instance](https://github.com/Megasploot/Dungeondraft/wiki/Asset-Instance) by its id.

&nbsp;

```gdscript
bool DeleteNodeByID(int id)
```
Tries to delete an [Asset Instance](https://github.com/Megasploot/Dungeondraft/wiki/Asset-Instance) by its id. Returns true if it succeeds.

&nbsp;