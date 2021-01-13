Cheat Codes are an easy way to make simple hacks, just find addresses you want to hack using Cheat Engine or IDA and then create a code. Cheat codes support simple conditions and most types.

## Create a cheat code mod

1. Create a lst file at the root of your mod folder. You can name it "Codes.lst" for example.
2. Open your mod.ini and add the following line: `Codes=[NAME].lst`

And it is done, codes you put into this file will be added (unchecked) to the manager's "Codes" page when your mod is enabled.

## Adding codes or patches

This is the header of a code or a patch:

```
[Code/Patch] NAME (Required)
// Example 1: Code "Something" Required
// Example 2: Patch "Something"
```

Notes:
* You can have as many headers in a file as you like, each header represents one checkable code in the manager.
* If **Required** is set, then the code will not show in the manager, it will be loaded automatically with your mod.
* A **Code** is executed every frame.
* A **patch* is only executed once at startup.

## Writing the cheat code

You can now write the code below the header. This is the format of a cheat code:

```
[opcode] [address] [value]
[opcode] [address] [value]
[opcode] [address] [value]
...
```

You can find a list of opcodes [here](https://github.com/sonicretro/sadx-mod-loader/blob/master/doc/codes.md). 

You can find examples of cheat code by opening the Manager's own Cheat Code file (in the Mods folder.)