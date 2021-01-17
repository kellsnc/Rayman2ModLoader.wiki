CNT (probably for container, or concatenate) are file containers with a basic folder structure. It is only used to store images in this game, although there is code suggesting it might have contained video files.

## Use with the Mod Loader

For mods, you can [[replace individual textures|Texture replacement]] stored in these archives using the Mod Loader.

For programming, [ModUtilies](https://github.com/kellsnc/Rayman2ModLoader/blob/master/ModUtilities/CNTArchive.cpp) contain a c++ CNT class if you want, and the [Rayman2Lib](https://github.com/szymski/Rayman2Lib) and [RayCarrot.Rayman](https://github.com/RayCarrot/RayCarrot.Rayman) projects contain c# serializers.

## Main file structure

|Variable|size|
|-|-|
|Folder count|0x4|
|File count|0x4|
|Are names encrypted? (0 or 1)|0x1|
|Use security check? (0 or 1)|0X1|
|Encryption Key|0x1|
|**Folders info**||
|Security Check|0x1|
|**Files info**||
|**Raw file data**||

*Encryption Key*: each byte of folder/files names are XOR with this value if the "are names encrypted" byte is 1.
*Security Check*: if the addition of each byte of each folder name in one byte is equal to this, the archive is valid. This is 0 if there are no folder or if the "use security check" byte is 0.

### Folder info structure

This only contains the folder paths (non null-terminated so use the name size to know where it stops.)

|Variable|size|
|-|-|
|Name size|0x4|
|Name string|0x1 * size|

Notes:
* If encryption is used, do `name[currentbyte] ^= encryptionKey;`.
* If folders have subfolders, you need to include the full path from the root for each subfolder. (ie. "folder1", "folder1\\child1")


### File info structure

The file name is not null-terminated, use the name size to know where it stops.

|Variable|size|
|-|-|
|Folder ID|0x4|
|Name size|0x4|
|Name string|0x1 * size|
|Raw data encryption key|0x4|
|Unknown|0x4|
|Pointer to raw file data|0x4|
|Size in byte of file data|0x4|

If encryption is used, do `name[currentbyte] ^= encryptionKey;`.