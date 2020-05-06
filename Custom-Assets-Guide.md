## 1. Preparing an asset folder
Extract the example template zip file to a location of your choice. You can locate the .zip either from the Package Custom Assets window button called 'Example Template' or in the install folder of Dungeondraft. On extracted, you can rename that folder to anything you prefer.

Inside the folder are files and sub-folders that Dungeondraft needs to determine each type of asset. The example tries to provide one example of each type of asset. Use these as references on how to author your own asset. For your own pack, you need an identical structure. You can opt to copy the structure found here or create your own.

You can skip to [Packaging the pack](#packaging-thepack) to test the example as is. Otherwise, proceed to add a few test assets yourself for the pack.

## 2. Authoring custom assets
There are two primary types of files to author. The PNG are your raw art files that will be used to display drawings inside /textures folder. The rest are JSON text files located inside the /data folder. The purpose of each JSON text file is desginated by their file extension (e.g. dungeondraft_wall informs Dungeondraft where the wall file and the default color are).

It is important to keep the PNG files in their respective folders, as Dungeondraft depends on these folders to determine what they will be used for. Subfolders inside these folders are okay, but really only necessary for the /objects folder to help organize a large library of objects.

### Objects
Objects are just PNG files. Once placed into /textures/objects/ or its subfolders, they will start showing up in Dungeondraft's library at the end of the list.

To help organize it, you can add Tags and Tagsets. Open 
/data/default.dungeondraft_tags in a text editor like Notepad++. You will see a JSON-like format for a section called Tags and a section called Sets. A Tag form a collection of objects, and a Set is a collection of Tags. Imagine Tags as descriptors of objects, and Sets as groups of Tags. These Tags can be same as existing ones in default Dungeondraft tags. These tags and sets will be merged with the default ones. You will need to revert to the Default tags under the Tag Browser if you have overwritten the default tags.

To make, custom colorable objects, draw the colorable area in generally reddish tone. Then inside the tags file, add the reference to the object under "Colorable" tag.

### Terrain
Terrain are seamless PNG files. Ideally they are 2048x2048 in size, but the most important feature is that they tile seamlessly. The terrain system has a hidden mechanic that reads the alpha channel of the PNG as a way to blend together different terrain based on depth. If you simply want normal blending, leave the alpha channel alone. Otherwise, read the next section.

Place them in /textures/terrain/

Terrain blend with each other based on the depth described in the alpha channel. The brighter the alpha, the taller in elevation that section of the terrain. In real-world analogy, if you draw snow on top of cracked earth, it should fill in the cracks first, because cracks are lower. Likewise, the cracked earth terrain in Dungeondraft has darker alpha for the cracks than the rest of the image. Therefore, when a user draws another terrain over the cracked earth texture, it will fill the cracks before filling the rest of the terrain.

### Materials
Materials are seamless PNG files. They require an additional border PNG, which is used to encircle each material. You should name the material and its borders *materialname*_tile.png and *materialname*_border.png respectively. Place them in /textures/materials/. Ideally, the border textures have at least a 1 pixel transparent gap at the top and bottom of the texture. The top of the border is the outer edge, while the bottom of the border will overlap the material.

### Tilesets
### Walls
/data/walls
### Paths
Paths are long PNGs. Make sure the image loops/tiles left to right. It is ideal to have at least a 1 pixel transparent gap at the top and bottom of the image to prevent float-point artifacts.
Place them in /textures/paths/.

### Portals
Portals are doors, windows, or anything else that can be connect two areas together. They must be exactly 256 pixels wide PNGs. Center the portal image. You do not need additional data for portals to work. Place them in /textures/portals/.

### Lights
Lights are grayscale PNG textures of square size. Dungeondraft will project a light through the image, allowing you to stylize them in many ways.
Place any light textures in /textures/lights/. No additional editing needed.

## 3. Packaging the pack
To bundle your custom assets, go to the dropdown menu inside Dungeondraft and select Package Custom Assets. It will pop open a new window (which may have led you to this guide). Click Browser for the Base Folder path and navigate to your pack folder. You will want to highlight the folder from the outside of the folder rather than inside, then click Select Folder.

Fill in the appropriate fields like the Name, Author, and Version. These fields are displayed to future users. Click Package to create the .dungeondraft_pack file. If you have already set a custom assets directory, it will place the pack there. Otherwise, it will default to the current user's My Documents folder.

## 4. Testing your assets
Once you created your pack, you can immediately test it by creating a new map and clicking on 💎Edit Asset Pack Selection. Your new pack should appear in the list. Check the checkbox for your pack, hit Accept, and create the new map. Now you can test your pack, and modify any issues.

In order to modify a pack, you will need to quit Dungeondraft and delete the .dungeondraft_pack file. Dungeondraft reads any packs into the memory, so you won't be able to modify existing packs without closing it first.

Please make sure to test all elements from your pack, test their functionality, and test saving them to a map.

## 5. Distributing the pack
Upload the .dungeondraft_pack to the server of your choice and share the link. That's it. I suggest www.cartographyassets.com.

If a user uses the pack to create a map, others who try to open the map will know they have to download this pack in order to open the map safely.

## Updating the pack
If you update your pack, you need to be cognizant of backwards compatibility. If your new pack only adds new assets or change their appearance, you can just delete your own pack and repackage it. Dungeondraft will treat the new version as the same pack as the previous one.

However, if you know that your new pack removes old assets, change their names, or in anyway corrupts maps that were created from the previous version, you need to make sure Dungeondraft treats this a different pack. You do this by going into the pack base folder and deleting the pack.json file before packaging it again.