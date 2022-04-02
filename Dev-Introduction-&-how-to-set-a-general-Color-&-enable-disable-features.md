## Introduction
You are most likely going to use only a two classes from this library, the main one, `ColoredGlowLib` and `Color`. The first one contains all the methods to set the various colors to entities, entitytypes, to updated the data on the client ecc. The other one is the class that, no surprise here, is the one that reperesents the colors used in this mod. (I couldn't use java.awt beacuse it's not supported on some devices).

In general, you will be using `ColoredGlowLib.#method()` to enable/disable/set something, and when you need to provide a color you will use a `new Color(red, green, blue)` or a `Color.translate#something#` or `Color.getWhiteColor` or similar stuff. The best way to learn what are the features of every class is just adding the library to you project and let the autocomplete function of your IDE show you all the methods you can use. Or you could read the javadocs by opening the sourcecode and looking at the stuff you need.

I will add a page describing at least the `Color` class

## Setting a general color for every entity
This is the most basic thing you can do with ColoredGlowLib, and possibily the one you are going to use the least. You just have to call:

`ColoredGlowLib.setColor(Color color);`

and supply the method with what is asking you, aka a Color object. As seen before, you can use a new instance of a Color, `new Color(r,g,b)`, and use an RGB value, or you can use an HEX value by calling `Color.translateFromHEX(String hex_color)`. You can also use color values (the ones that represnt a color value in a single integer) by using `Color.translateFromColorValue(int colorvalues)`. There is quite a bit of stuff you can use yes.

If you want every entity to glow rainbow, you have to instead use:

`ColoredGlowLibsetRainbowChangingColor(boolean b);`

## Enable/Disable some features
Maybe you want only set a custom glow color for EntityTypes but not for entities, so you want to disable that feature. Well, now (well, you could from the start, so it's not "now now", but you get the point) you can do that:


### Methods to enable or disable features
Unless otherwise specified, this are all default true
| Method | What it does |
|----|---------------|
| #setPerEntityTypeColor(boolean b) | If false, disables checking for a Color specific to an EntityType | 
| #setPerEntityColor(boolean b) | If false, disables checking for a Color specific to an Entity |
| #setOverrideTeamColors(boolean b) |Set this to true to override the default minecraft team colors even if the entity is in a team(deafult false) |
