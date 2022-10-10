## Introduction
You are most likely going to use only a two classes from this library, the main one, `ColoredGlowLib` and `Color`. The first one is an object that contains all the methods to set the various colors to entities, entitytypes, to updated the data on the client ecc. The other one is the class that, no surprise here, is the one that reperesents the colors used in this mod. (I couldn't use java.awt beacuse it's not supported on some devices).

In general, you will be using 
```java
ColoredGlowLib my_instance = ColoredGlowLibMod.getLib();
my_instance.method();
``` 
or even

```java
ColoredGlowLibMod.getLib().method();
``` 

to enable/disable/set something, and when you need to provide a color you will use a `new Color(red, green, blue)` or a `Color.translate#something#` or ```Color.getWhiteColor();``` or similar stuff. The best way to learn what are the features of every class is just adding the library to you project and let the autocomplete function of your IDE show you all the methods you can use. Or you could read the javadocs by opening the sourcecode and looking at the stuff you need.

Remember, it's better to check if you are on the server thread or not before calling these methods! (`!world.isClient`)

The library is now an object, to make it easier for it to be an optional dependency. If the mod is present you use your own instance, if it's not you simply don't event create it to begin with.

### Updating data for the clients
After you have set the color to an entity, entitytype, in general or whatever you have to send the updated information to the clients (or the client if run in singleplayer). Generally you can send the packets to the player, by doing so:

```java
coloredGlowLibInstance.sendDataPacketsToPlayers(MinecraftServer server);
```

As you can see, you need to supply the server object in which the mod is run on. If you have a way to get it, great use that, otherwise after the mod has finished loading the data on serverside (in singleplayer, when the world finished loading) you can use `ColoredGlowLib.getServer()`. 
To check if the mod is ready, use `ColoredGlowLib.isReady()`, which returns true if it is, and false if it hasn't finished yet. 

The other way you can update the data for the client, is by calling the method:

```java
coloredGlowLibInstance.updateData(MinecraftServer server);
```

Which also saves the data permanetly on the file and optimizes it (removes any "#ffffff" values, which are useless). This operation is done every 10 seconds automaticly (10 seconds, not 10 ticks!). Good, this is basicly all you need to know to get started.

I will add a page describing at least the `Color` class, maybe