You can do complex mods by using DLL injection.

The Mod Loader will load a DLL for you as soon as the loader is attached, from there you'll be able to do what you want in c++.

## 1. Prerequisite
You will need **Visual Studio**. Download Visual Studio Community here [https://visualstudio.microsoft.com/fr/downloads/](here).

In the installation configuration, click "Desktop Development with c++" and hit Install.<br>
_Note: you only need the toolkit (the latest is v142), the SDK and the debugger._

![GIF showing how to download c++ components into VS](https://user-images.githubusercontent.com/32032763/85238731-4490ed80-b430-11ea-9a9e-d51ab161ccb7.gif)

## 2. Set up the DLL Project

Now we need to create an empty dll.

1. Click on "Create a new project" on the starting page. If there's no starting page, click on "File" then "New project".
2. Select the Dynamic Link Library template
3. Choose a name and a location for your project.

Navigate to the location you chose for the project.
* The folder where the `.sln` file is is called the *Project folder*
* The subfolder containing the `.vcxproj` files is called the *Solution folder*.

## 3. Set up the mod loader includes

The Mod Loader includes contain functions, variables, structures and enums from the game. 

1. Download the content of the [include folder](https://github.com/kellsnc/Rayman2ModLoader/tree/master/Rayman2ModLoader/include) of the Mod Loader.
2. Put the includes into your solution folder.
3. In Visual Studio, open `pch.h` or `stdafx.h` depending on your environment, and add `#include "Rayman2ModLoader.h"` below the existing includes.
4. Build the solution ("Build" in the top panel -> "Build Solution") to check if it works.

If compilation fails be sure that you are compiling in **x86 mode** (top panel), that `#include "Rayman2ModLoader.h"` is below everything and that in the properties of your project ("Project" in the top panel -> "Properties") you are using an existing SDK and toolset.

## 4. Create the Entry Points

You have everything needed for the dll, now we just need to provide the entry points.
In Visual Studio, add a new cpp file in the "Source Files" filter.

![Screenshot of how to add a cpp file to the Source Files filter](https://user-images.githubusercontent.com/32032763/85241568-82940e80-b43c-11ea-828a-80b1906a3854.jpg)

Name it whatever you want, and then insert the code below. 
Note that you can remove the entry points that you don't need.

```
#include "pch.h"
// or #include "stdafx.h" for previous Visual Studio versions

extern "C"
{
	__declspec(dllexport) void __cdecl Init(const char *path, const HelperFunctions &helperFunctions)
	{
		// Executed at startup, contains helperFunctions and the path to your mod (useful for getting a custom config file.)
		// This is where we override functions, replace static data, etc.
	}

	__declspec(dllexport) void __cdecl OnFrame()
	{
		// Executed every running frame of the Rayman2 engine.
	}

	__declspec(dllexport) void __cdecl BeforeRender()
	{
		// Executed before the game renders anything for this frame.
	}

	__declspec(dllexport) void __cdecl AfterRender()
	{
		// Executed after the game as rendered the frame.
	}

	__declspec(dllexport) void __cdecl OnExit()
	{
		// Executed when the game is about to terminate.
	}

	// This is needed for the Mod Loader to recognize the DLL.
	__declspec(dllexport) ModInfo Rayman2ModInfo = { ModLoaderVer }; 
}
```

And it is done, you can now build the solution just like we did previously, and it will output a valid DLL.

## 5. Add the DLL to the mod folder

Now the last thing you need to do is add `DLLFile=DLLNAME.dll` to your mod.ini, and move the DLL into your mod folder. The DLL will be located in the Debug/Release folder at the root of your project folder. Don't forget to enable the mod in the Mod Manager!

**Important:** If you want to release your mod online, be sure to set the build mode (top panel) to `Release`, otherwise only people with the debugger will be able to run your mod.