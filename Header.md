# Overview

Header is the class where information about the map meta data and custom assets is stored. It is safe to read the data within but dangerous to modify anything. Can be accessed through ```Global.Header```.

## Properties

```gdscript
String CreationBuild
```

Gets the identifying build version the map was first created in.

&nbsp;

```gdscript
Array CreationDate
```

Gets an array of data with information about the creation date and time.

&nbsp;

```gdscript
bool UsesDefaultAssets
```

Gets whether or not the map uses the default Dungeondraft assets. Most do.

&nbsp;

```gdscript
Array<AssetPack> AssetManifest
```

Gets an array of AssetPack that the map creator included within the map. See [AssetPack](https://github.com/Megasploot/Dungeondraft/wiki/AssetPack).

&nbsp;