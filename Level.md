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

&nbsp;

```gdscript
Node2D Portals
```
Gets the parent class that controls the Portals. This class is not special to Dungeondraft. You can get an Array<Portal> of all portals by call get_children() on this property.

&nbsp;

```gdscript
Pathways Pathways
```
Gets the parent class that controls the Pathways.

&nbsp;

```gdscript
Objects Objects
```
Gets the parent class that controls the Objects.

&nbsp;

```gdscript
Roofs Roofs
```
Gets the parent class that controls the Roofs.

&nbsp;

```gdscript
Lights Lights
```
Gets the parent class that controls the Lights.

&nbsp;

```gdscript
Texts Texts
```
Gets the parent class that controls the Texts.

&nbsp;