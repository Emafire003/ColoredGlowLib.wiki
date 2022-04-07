## Setglowcolor command
With this command you can set an entity's color to an RGB value, express in hexadecimal value (aka a string of RRGGBB). You can use color pickers to chose the color you want, like [this one](https://coolors.co) for example. Anyway, this is the syntax of the command:

#### `/setglowcolor <target>/<entitytype> <color>`

The `target` parameter is the entity you want to target, so `@p`, `Emafire003`, the `uuid` of the entity in front of you etc. 
The `entitytype` parameter is the type entity you want to target, a bit like in /summon command, so `minecraft:cow`, `minecraft:armor_stand`, `minecraft:parrot` etc. 
It is not recommended to use `@e`, `@a` and similar stuff that targets a lot of entities since it could casue lag, so use the entitytype parameter instead please. If you want you can use it anyway, for ~100/500ish entities it should run just fine, maybe even a lot more but I'm not even going to test it.

The `color` parameter is a hexadecimal color code (like `ff85ab`, `750711`, `abc`, `123`, `a7e` etc.). You have to write it without the `'#'` since minecraft interprets it as a beginning of a tag or something (which is not what it should be doing in this case). In alternative you can provide the word `rainbow` that will make the entity glow, you guessed it, rainbow (surprise suprise, there is another way to get an entity glowing rainbow, try to find it your self :D)

**Example:**

`/setglowcolor minecraft:polar_bear 1fb19e`

or

`/setglowcolor Notch F31`

![polaro bearo](https://user-images.githubusercontent.com/29462910/160243825-378adc0c-f405-4a96-9c00-c22c2414c492.png)

## overrideTeamColors Gamerule
By default this mod does not override the default minecraft team colors, the 16 you can set to a team and see when you join said team. If you want to instead override them, so when you join a team you display your own color instead of the team's you can set this gamerule to `true` by doing:

`/gamerule overrideTeamColors true`

