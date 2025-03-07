# Welcome to the random-airdrops wiki!
Here's some useful information, if you ever wanted to make custom airdrops using this mod


***

## Custom spawn coordinates
First of all, go to your user folder (C:/users/your-username/), then Zomboid/Lua/      
Here you'll need to find AirdropPositions.ini. It won't be there, if you never played with this mod.

To create a spawnpoint for an airdrop, simply follow this format:

```
{ x = 12345, y = 12345, z = 0, name = "WestPoint_School" }
```

Full example of the file you can find [here](https://github.com/AnimeSosiska/random-airdrops/blob/main/Examples/AirdropPositions.ini)

### But there's a problem.
You need to create a translation file for airdrop positions. Don't worry, it's as simple, as creating a spawnpoint.

***

## Translation file for spawnpoints
Go to your user folder (C:/users/your-username/), then Zomboid/mods

Here you'll need create a couple of folders, like this: `SomeNameYouLike/common/media/lua/shared/Translate/YourLanguageCode`. Then, create `IG_UI_YourLanguageCode.txt`-file
In the end you will hame something like this: `customTranslation/common/media/lua/shared/Translate/EN/IG_UI_EN.txt`

* Your language code you can find on [pz-wiki](https://pzwiki.net/wiki/Translations) under Languages -> Build 42

### What to put into IG_UI file
Example for english:
```
IGUI_EN = {
   IGUI_Airdrop_Name_WestPoint_School = "near West Point school",
}
```
Here's an example with what you should change, wrapped in {}:
```
IGUI_{YourLanguageCode} = {
   IGUI_Airdrop_Name_{YourSpawnpointName} = "{description where it will drop - for radio broadcast}",
}
```
Save the file, and you're good to go!

***

## Custom loot tables
First of all, go to your user folder (C:/users/your-username/), then Zomboid/Lua/   
Here you'll need to find AirdropLootTable.ini. It won't be there, if you never played with this mod.

Here's an [example file](https://github.com/AnimeSosiska/random-airdrops/blob/main/Examples/AirdropLootTables.ini)

### Attributes
Every element in this file have this attributes:

* `type` - the type of an element
* `chance` - with what chance a child will be called
* `child` - For combo/oneof it will be a `list`. For items it will be a `Script Name`
* `id` - If an element with some id already spawned (not only items) - other elements with the same id won't be spawned 
* `quantity` - How many times try to spawn this element. For example, with quantity of 10 and chance less than 100% - an element could be spawned from 0 to 10 times  

### Types
`combo`: it creates a list of something you put in it, having some chance for spawn. For example, if your combo have a chance of 50, that means that there's a 50% chance for this combo to exist (That doesn't mean that items inside this combo will have half of their chance to spawn)


Code example:
```
{
    type = "combo",
    chance = 50,
    child = {
      ...
    }
  }
```

`oneof`: it creates a list of something you put in it, and roll for only one of it's elements

Code example:
```
  {
    type = "oneof",
    chance = 100,
    child = {
      ...
    }
  }
```

`item`: well, it's an item...

Code example:
```
{
  type = "item,
  chance = 100,
  id = 0,
  child = "Base.Axe",
}
```