If you want to mod the game, you should create a mod environment.

## Using the Mod Manager
To do so, open the Mod Manager, click the `+` button and fill in the form.

<img width="290" alt="Image showing the Add button on the Manager" src="https://user-images.githubusercontent.com/32032763/104422430-0f3f1f00-557d-11eb-8f56-92a1fd7a3e18.png">

The new mod form will look like this:

<img width="340" alt="Add new mod, page 1" src="https://user-images.githubusercontent.com/32032763/104422432-0fd7b580-557d-11eb-971c-a6838d13b3ba.png">
<img width="340" alt="Add new mod, page 2" src="https://user-images.githubusercontent.com/32032763/104422433-10704c00-557d-11eb-8186-d4485071192a.png">

Click "Add" and your mod will be add to the list, you can then proceed to other tutorials.

## Creating a mod manually
You can also create a folder in your `Mods` folder, and create a mod.ini file into it. 

Here are all the options available to you: (remove unnecessary ones)

```
Name=(If not set, will use the folder name)
Description=
Author=
Version=
Category=(If not set, will try to use GameBananaItemType.)
DLLFile=(For DLL injection.)
EXEFile=(Executable opened by clicking "Save and Play.")
GameBananaItemType=(For updates.)
GameBananaItemId=(For updates.)
GitHubRepo=(For updates.)
GitHubAsset=(For updates.)
UpdateUrl=(For updates.)
ChangelogUrl=(For updates.)
GLI_DllFile=(For custom graphics DLL.)
GLI_Dll=(For custom graphics API.)
WindowTitle=(Changes the name of the window.)

[ReplaceFiles]
(See "File replacement" tutorial)

[SwapFiles]
(See "File replacement" tutorial)

[IgnoreFiles]
(See "File replacement" tutorial)
```