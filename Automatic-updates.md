The Mod Loader supports automatic updates for mods with 3 different methods.

* FTP Updates: just paste a link to the location of your mod on your server.
* GitHub updates: use the release system of GitHub to prompt updates.
* GameBanana updates: use the update system of GB to prompt updates.

## 1. Set up your mod.ini

You can either use the "Add new mod" form, or edit the mod.ini if your mod already exists. 

You only need to do this step once.

<img width="540" alt="Add new mod, page 2" src="https://user-images.githubusercontent.com/32032763/104422433-10704c00-557d-11eb-8186-d4485071192a.png">

### FTP Updates

```
UpdateUrl=http://mywebsite.someweirdfreewebhosturl.net/my-cool-mod
ChangelogUrl=(optional, will display a text document to explain the changes)
```

### GitHub Updates

```
GitHubRepo=CoolGuy/MyCoolMod
GitHubAsset=MyMod.7z
```

### GameBanana Updates

```
GameBananaItemType=type (before the ID in the URL to your mod page)
GameBananaItemId=ID (at the end of the URL to your mod page)
```

## 2. Generate the manifest

Once your mod is done and doesn't need any other changes, you need to generate the manifest. To do so, right click on your mod, then "developer" > "generate manifest". The manifest tells the mod loader which files need replacement compared to the current version of the user.

**Every time you're uploading an update, you have to regenerate the manifest!**

<img width="540" alt="Image showing how to generate the manifest" src="https://user-images.githubusercontent.com/32032763/104434965-28030100-558c-11eb-9662-7005bc070bc6.png">

## 3. Declaring an update

* If you're using FTP updates, you just need to replace files in your FTP and it will see that the version is different. 
* If you're using GitHub update, just create a new release and it will prompt the user an update is available. 
* If you're using GameBanana, simply click "Add update" on your mod's page to prompt the user of an update.