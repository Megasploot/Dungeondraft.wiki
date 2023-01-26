# Overview

The Level class represents a map canvas layer (not the same thing as an asset's layer). Best to think of it as a level or floor in a dungeon. Every new level is at a different elevation.

Of course, a user may choose to use a level to separate space in other manners or to conceal objects. It does not strictly have to represent a new floor.

## Properties

```gdscript
int ID
```
Gets the number associated with this Level.

&nbsp;

```gdscript
FloorTileMap TileMap
```
Gets the parent class that controls Building Tool textures.

&nbsp;

```gdscript
FloorShapes FloorShapes
```
Gets the parent class that controls Building Tool shapes.

&nbsp;

```gdscript
PatternShapes PatternShapes
```
Gets the parent class that controls Pattern Shapes.

&nbsp;

```gdscript
CaveMesh CaveMesh
```
Gets the parent class that controls the Cave.

&nbsp;

```gdscript
Terrain Terrain
```
Gets the parent class that controls the Terrain.

&nbsp;

```gdscript
WaterMesh WaterMesh
```
Gets the parent class that controls the Water.

&nbsp;

```gdscript
Walls Walls
```
Gets the parent class that controls the Walls.

Call get_children() on this class to return Array<Wall> of all walls on this level. See Wall.

&nbsp;

```gdscript
Node2D Portals
```
Gets the parent class that controls the Portals. This class is not special to Dungeondraft. 

Call get_children() on this class to return Array<Portal> of all portals on this level. See Portal.

&nbsp;

```gdscript
Pathways Pathways
```
Gets the parent class that controls the Pathways.

Call get_children() on this class to return Array<Pathway> of all paths on this level. See Pathway.

&nbsp;

```gdscript
Objects Objects
```
Gets the parent class that controls the Objects.

Call get_children() on this class to return Array<Prop> of all objects on this level. See [Prop](https://github.com/Megasploot/Dungeondraft/wiki/Prop).

&nbsp;

```gdscript
Roofs Roofs
```
Gets the parent class that controls the Roofs.

Call get_children() on this class to return Array<Roof> of all roofs on this level. See Roof.

&nbsp;

```gdscript
Lights Lights
```
Gets the parent class that controls the Lights.

Call get_children() on this class to return Array<Light> of all lights on this level. See Light.

&nbsp;

```gdscript
Texts Texts
```
Gets the parent class that controls the Texts.

&nbsp;