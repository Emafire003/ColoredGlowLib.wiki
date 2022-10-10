## The Config file
The config files are located in your games folder under the `config/coloredglowlib/` directory. There are two files there, the only one you should be touching is the `coloredglowlib_config.yml`, the data file is instead the one that stores the UUID of Entities/EntityTypes and their color. 

It is pretty staright forward, you simply open the file with something like Notepad++ and edit the settings from there. 

There are a few settings to customize your experience, they all are "boolean" values, which means they are either active or inactive, true or false, and this settings are: 
- PerEntityColor -> Enabled by default, allows every entity to have their own glow color. If disabled, all entities will follow their entitytype's color.
- PerEntityTypeColor -> Enabled by default, allows every EntityType (such as sheep, cow, zombie) to have their own glow color. If disabled, all entities will follow the default color.
- GeneralizedRainbow -> Disabled by default, if enabled makes every entity glow rainbow, regardless of the default color or other settings.
- OverrideTeamColors -> Disabled by default, if enabled will give priority to the color setted by the mod instead of the color assigned by Minecraft vanilla to an entity which is part of a team.

All of this is also written inside the config file itself. Once you have edited the file either restart your game or use the `/cgl config reload` command in-game!