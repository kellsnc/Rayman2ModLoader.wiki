The Mod Loader supports "soft" file replacement, this allows you to keep the original game files and manage your files better.

## Using the automatic method
The main file replacement method is to just put the new files into your mod's folder, following the game folder hierarchy. For example if you want to replace "Textures.cnt", create a folder named "Data" in your mod's folder, then put your new "Textures.cnt" in it.

_Note: you can also replace files in the "DLL" folder._

![Example of a mod's folder replacement structure](https://user-images.githubusercontent.com/32032763/104425734-50393280-5581-11eb-99c9-2fbe73da7a6a.png)

## Using the manual method
You can also edit your `mod.ini` file by adding groups to it:

```
[ReplaceFiles]
Data/Textures.cnt=Data/MyTextures.cnt 
(Whenever the game requests "Textures.cnt", the loader will redirect it to "MyTextures.cnt" in your mod)

[SwapFiles]
Data/Textures.cnt=Data/MyTextures.cnt
(This will swap the two files around: if the game requests "MyTextures.cnt", it will load "Textures.cnt" and vice versa.)

[IgnoreFiles]
Data/Textures.cnt
(The mod loader won't replace the "Textures.cnt" that is in your mod folder.)
```

If you're an experienced user, you can also replace the Glide API using these lines. When your mod is enabled, the loader will read the new API and add that API to the list of API in the "Options" tab.

```
GLI_DllFile=GliVd1 (the game will read "dll/GliVd1Vf.dll")
GLI_Dll=Glide2
```

## Using DLL Injection

You can use helperFunctions that is passed through your mod's init function.

```
helperFunctions->_ReplaceFile("Data\\Textures.cnt", "Data\\MyTextures.cnt");
```
