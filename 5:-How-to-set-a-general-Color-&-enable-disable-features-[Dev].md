## Setting a general color for every entity
This is the most basic thing you can do with ColoredGlowLib, and possibily the one you are going to use the least. You just have to call:

```java
coloredGlowLibInstance.setColor(Color color);
```

and supply the method with what is asking you, aka a Color object. As seen before, you can use a new instance of a Color, `new Color(r,g,b)`, and use an RGB value, or you can use an HEX value by calling `Color.translateFromHEX(String hex_color)`. You can also use color values (the ones that represnt a color value in a single integer) by using `Color.translateFromColorValue(int colorvalues)`. There is quite a bit of stuff you can use yes.

(UPDATE: Remember that you now have to get an instance of the ColoredGlowLib class, by doing 
`
ColoredGlowLib coloredGlowLibInstance = ColoredGlowLibMod.getLib();
`
)

If you want every entity to glow rainbow, you have to instead use:

```java
coloredGlowLibInstance.setRainbowChangingColor(boolean b);
```

## Enable/Disable some features
Maybe you want only set a custom glow color for EntityTypes but not for entities, so you want to disable that feature. Well, now (well, you could from the start, so it's not "now now", but you get the point) you can do that:


### Methods to enable or disable features
Unless otherwise specified, this are all default true
| Method | What it does |
|----|---------------|
| #setPerEntityTypeColor(boolean b) | If false, disables checking for a Color specific to an EntityType | 
| #setPerEntityColor(boolean b) | If false, disables checking for a Color specific to an Entity |
| #setOverrideTeamColors(boolean b) |Set this to true to override the default minecraft team colors even if the entity is in a team(deafult false) |
