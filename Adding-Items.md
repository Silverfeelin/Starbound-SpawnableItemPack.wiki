This page will show you how to create a patch that adds the items from any mod or asset folder to the Spawnable Item Pack interface. If you're only trying to use the mod, please return to the [repository overview](https://github.com/Silverfeelin/Starbound-SpawnableItemPack).

**Quick Navigation**

* [Known Limitations](#known-limitations)
* [Requirements](#requirements)
* [Creating the Patch](#creating-the-patch)
* [Applying the Patch](#applying-the-patch)

### Known Limitations

* If the first item in your patch doesn't exist in-game, no items from the patch will be loaded. If the first item does exist, every item (including other items that don't exist) will be loaded. This is done to keep the load timers lower than they could or should be.
* Not all item categories can be determined. Mod-specific categories are not supported.
* The preview image is usually guessed; some preview images will look off in-game.
* Duplicate items are not filtered out. If mods overwrite existing items (or items also present in other mods), these items will be listed twice.

### Requirements

To make a patch file, you'll need the following:

**Spawnable Item Fetcher** *(Requires [.NET Framework 4.5](https://www.microsoft.com/en-us/download/details.aspx?id=30653))*

You can find the tool in the [source code](https://github.com/Silverfeelin/Starbound-SpawnableItemPack/archive/master.zip) (`/SpawnableItemFetcher/build/`). Make sure to unpack all files at this location to the same folder.  
It is not included on the release page as it's not part of the actual mod. 

| ![Unpacked application files](https://raw.githubusercontent.com/Silverfeelin/Starbound-SpawnableItemPack/master/wiki/fetcher-files.png) |
|---|

**Unpacked Mod**

The mod you're trying to make a patch for should be unpacked. If you have a packed mod, please [unpack it](http://community.playstarbound.com/threads/how-to-successfully-pack-and-unpack-pak-files.66649/) first.

On this page, Frackin' Universe 5.1.8 is used as an example.  
You can find Frackin' Universe by Sayter here: https://github.com/sayterdarkwynd/FrackinUniverse

| ![Mod folder contents](https://raw.githubusercontent.com/Silverfeelin/Starbound-SpawnableItemPack/master/wiki/fetcher-mods.png) |
|---|

### Creating the Patch

1. Open the `create_patch.bat` file in a text editor.
    * You can create a copy of this file, change it's name, but make sure to keep it in the same folder as the other files.
1. Set the first path to the full path of your unpacked mod. You should now have something like this:
```
"SpawnableItemFetcher.exe" "C:\Steam\steamapps\common\Starbound\mods\FrackinUniverse-5.1.8" "D:\Path\To\Mod\sipCustomItems.json.patch"
```
3. Set the second path to the output location for your patch file. You should end up with something like this:  
```
"SpawnableItemFetcher.exe" "C:\Steam\steamapps\common\Starbound\mods\FrackinUniverse-5.1.8" "C:\Program Files\SpawnableItemFetcher\sipCustomItems.json.patch"
```
4. Save and run the batch file. It will scan the assets until `Press any key to exit...` appears on the screen. The patch file can now be found at the location specified earlier.
    * If the target file already exists, you will be asked to overwrite the file. Simply press `1` to overwrite, or any other key to cancel.

![Generation progress](https://raw.githubusercontent.com/Silverfeelin/Starbound-SpawnableItemPack/master/wiki/fetcher-console.png)

### Applying the Patch

Now that you have the patch file, it is time to make the Spawnable Item Pack use it.

1. Create or open a mod folder. It is recommended to create a new mod folder for the patch.
    * Do not put the patch file in the Spawnable Item Pack mod.
2. Copy or move the patch file into the root of this mod folder.
3. Create or open the `.metadata` or `_metadata` file.
    * If you're creating a new metadata file, see [Modding:Basics](http://starbounder.org/Modding:Basics) on the Starbounder wiki.
4. Add `SpawnableItemPack` as a dependency in the metadata file. It is recommended to add the mod under `includes`, but you can also add it under `requires`. Ignoring the other data, your metadata file should now contain:  
```json
"includes" : [
  "SpawnableItemPack"
]
```

| ![Applied patch](https://raw.githubusercontent.com/Silverfeelin/Starbound-SpawnableItemPack/master/wiki/fetcher-patched.png) |
|---|

You should now see the items in the Spawnable Item Pack. If you had your game open, make sure to restart it first.

![In-game result](https://raw.githubusercontent.com/Silverfeelin/Starbound-SpawnableItemPack/master/wiki/fetcher-furesult.png)