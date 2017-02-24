#Modding

As of february 23, 2017, RopasciRPG introduced the concept of modding. Mods allow you to change any aspect of the code, or to add any kind of code, to the game.

You can add new items, enemies, weapon tiers, shops, locations and more through modding. Modding also allows you to easily pack up this code and distribute it to others, so that they too can enjoy your creation.

Please note that savegames created in vanilla RopasciRPG are not compatible with savegames created in a modded version of RopasciRPG.

##Getting started
You will notice that in your download of RopasciRPG, there is now a directory called `mods`. Herein is a file called `autoload.py`. Autoload ensures that all mods placed in this directory will be loaded upon game launch.

To create a new mod, create a directory in your `mods` directory. Call it whatever you want your mod to be named. Within your new mod directory, only one file is required of you to have. This it the `mod.json` file. In here you need to define a name for your mod, and if you want to, you can define a lot of other information, such as author, description, and so on and so forth.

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

Want to change the initial menu, by adding another option for people to select? Simply go to the file in which the initiate() function is located (`loops/initiate.py` as of writing) and copy the contents of the function into one of your `.py`-files, retaining the function name (in this case `def initiate()`). Your custom initiate function will now be loaded instead of the vanilla function. An example of a custom initiate function could look like this:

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

![screen shot 2017-02-23 at 17 26 39](https://butt.githubusercontent.com/assets/7118482/23268234/588e530a-f9ed-11e6-8a24-5492a3229aae.png)
![screen shot 2017-02-23 at 17 26 47](https://butt.githubusercontent.com/assets/7118482/23268235/58a96ad2-f9ed-11e6-9ed2-c15a9f10788b.png)

In this manner you can change all functions, classes and variables to match exactly the type of game you're dreaming of!

##Examples
###Adding a new enemy
To add a new enemy you need the following code in one of your mod's `py`-file. We will call the enemy "Earthworm".

```python
enemies['earthworm'] = Enemy("Earthworm", "earthworm", ["..."])
l1mobs.append("earthworm") # Can also be appended to l2mobs or l3mobs, for level 2 or level 3 mobs.
```

Of course the Enemy() class takes a huge load of arguments, all of which can be found in the `classes.py` file.

Please note that the l1mobs, l2mobs, and l3mobs lists are currently listed as "to be deprecated", and as such they will soon cease to exist. This will be replaced by you defining the level of the enemy during creation of it, and nothing more. This will make it easier to create more levels and manage your enemies.

###Clearing up all enemies
If you want to remove all vanilla enemies, so that you can add your own, use the following code:

```python
enemies = {}
l1mobs = []
l2mobs = []
l3mobs = []
```