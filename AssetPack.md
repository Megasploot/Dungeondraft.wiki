# Overview

AssetPack is the class where information about a custom Asset Pack is stored. It is only safe for reading, not for writing.

## Properties

```gdscript
String Name
```

Gets the human readable name of this pack.

&nbsp;

```gdscript
String ID
```

Gets the unique ID of this pack. Equivalent to the folder name where assets are stored inside res://packs/.

&nbsp;

```gdscript
String Version
```

Gets the string of the version the pack creator designated.

&nbsp;

```gdscript
String Author
```

Gets the name of the author.

&nbsp;

```gdscript
Texture Preview
```

Gets the Godot Texture that previews the asset pack.

&nbsp;

```gdscript
String Keywords
```

Gets the comma delimited set of keywords that a pack creator chose for the pack. Searchable within the window.

&nbsp;

```gdscript
bool AllowThirdPartyUse
```

Gets the bool that indicates the author agreed to allow 3rd party software to use this pack. If the author of the pack is not the copyright holder of the assets within it, then this bool is null and void. Double-check that the person who packed the assets is indeed the artist who created the assets.

&nbsp;

```gdscript
bool OverrideCustomColor
```

Gets a bool indicating that this pack includes its own custom color tags.

&nbsp;

```gdscript
String Path
```

Gets the path used within the Godot file system to navigate to the assets contained in this pack.

&nbsp;