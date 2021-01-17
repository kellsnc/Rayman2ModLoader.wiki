Every textures in this game are stored in two [[CNT files]] at the root of the `Data` folder. CNT files are simply containers for files with a basic folder system.

You can either replace the whole CNT file or use the Mod Loader's individual texture replacement system.

## Replacing the whole CNT file

You can use the Rayman Control Panel to open and edit CNT files, there is no standalone tool for that right now. Then, put the edited CNT in your mod folder, in a "Data" subfolder.

*Important: make sure the replaced texture has the same resolution, this limitation will be removed in a later version.*

## Replacing single textures (from ver. 1.1)

1. Create a folder with the same name as the archive you're replacing (including `.CNT`!)
2. Create the same folder hierarchy of the image(s) you're replacing.
3. Put the image either in the internal `.GF` format (faster) or in `.PNG` format.
4. *Important: make sure the replaced texture as the same resolution, this limitation will be removed in a later version.*

For example if you're replacing the main character's body you can put your image at:
`Data\Textures.cnt\textures_personnages\habits\ray_rt_corp02.png`