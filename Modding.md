#Modding

As of february 23, 2017, RopasciRPG introduced the concept of modding. Mods allow you to change any aspect of the code, or to add any kind of code, to the game.

You can add new items, enemies, weapon tiers, shops, locations and more through modding. Modding also allows you to easily pack up this code and distribute it to others, so that they too can enjoy your creation.

##Getting started
You might have noticed that in your download of RopasciRPG, there is now a file called `modload.py` in the `tools` directory. Modload ensures that all mods placed in a `mods` directory next to the `rrpg.py`-file will be loaded upon game launch.

To create a new mod, create a directory called `mods` next to rrpg.py. In here, create a directory for your mod. Call it whatever you want your mod to be named. Within your new mod directory, only one file is required of you to have. This it the `mod.json` file. In here you need to define a name for your mod, and if you want to, you can define a lot of other information, such as author, description, and so on and so forth.

The contents of a minimal `mod.json` file will look like this:
```json
{
	"name": "Example mod"
}
```

Furthermore you need som `.py`-files, which will actually contain your code. Modding does at the moment not support recursiveness, so you cannot place a `.py`-file in a subdirectory within your mod directory. In this case, that `.py`-file will not be loaded.

You can call your `.py`-files whatever you like, but a good idea is to name them in a manner that makes sense.

##Coding
A good rule of thumb is to not remove any original functionality of the game without the user knowing so. You can redefine any variable, function or class from within your mods.

Want to change the initial menu, by changing the title? Simply go to the file in which the initiate() function is located (`loops/initiate.py` as of writing) and copy the contents of the function into one of your `.py`-files, retaining the function name (in this case `def initiate()`). Your custom initiate function will now be loaded instead of the vanilla function. An example of a custom initiate function could look like this:

```python
def initiate():
	clear()

	print(
"""Welcome to RopasciMODDED.

Please select an option.
1) New game
2) Load game
3) Instructions
4) About
5) Mod info
6) Exit game""")

	menuselection = input("> ")

	if menuselection == "1":
		ng1()
	elif menuselection == "2":
		load()
	elif menuselection == "3":
		instructions()
	elif menuselection == "4":
		about()
	elif menuselection == "5":
		modinfo()
	elif menuselection == "6":
		gameexit()
	else:
		initiate()
```

Where the changes with and without the mod would look like this:

![screen shot 2017-02-23 at 17 26 39](https://cloud.githubusercontent.com/assets/7118482/23268234/588e530a-f9ed-11e6-8a24-5492a3229aae.png)
![screen shot 2017-02-23 at 17 26 47](https://cloud.githubusercontent.com/assets/7118482/23268235/58a96ad2-f9ed-11e6-9ed2-c15a9f10788b.png)

In this manner you can change all functions, classes and variables to match exactly the type of game you're dreaming of!

##Disabling mods
If you have a mod in the mod directory, but you do not wish for RopasciRPG to load the mod, simply create an empty file called "disabled" (with no extension) in the mod directory, and the mod will not be loaded.

##Examples
###Adding a new enemy
To add a new enemy you need the following code in one of your mod's `py`-file. We will call the enemy "Earthworm".

```python
enemies['earthworm'] = Enemy("Earthworm", "earthworm", ["..."])
```

Of course the Enemy() class takes a huge load of arguments, all of which can be found in the `classes.py` file.

###Clearing up all enemies
If you want to remove all vanilla enemies, so that you only have your own, simply clear out the enemies dict:

```python
enemies = {}
```

###Adding a new item
Adding a new item works much in the same manner as adding a new enemy.  

To add a new item you need the following code in one of your mod's `py`-file. We will call the item "MASSIVE Health Potion".

```python
items['mashp'] = Item("MASSIVE Health Potion", "mashp", "Gives you 10 HP!", "You do not need a health potion at this time", "20", "heal", "10", "1")
```

This item will heal the player 10 (as defined by "heal" and the last "10" above). It will cost a measly 20 gold and requires you to be level 1 to buy and use.  

For custom item effects, you have to redefine the `applyeffect` function found in `entities/itemeffects.py`. You'll notice that as of writing this there are three effects there: "heal", "detect", and "flee". You can dig a little into the code to see how it all works

###Clearing up all items
If you want to remove all vanilla items, so that you only have your own, simply clear out the items dict:

```python
items = {}
```

Please note that by default a player starts with 1 Health Potion as defined in the __init_ function of the Player class in `classes.py`. If you remove this item, redefine the Player class to ensure no breakage.