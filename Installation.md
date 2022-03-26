# Installation

### Normal Player / Modpack dev
If you are a player and you want to install this mod to change the color of the Glowing effect on your own, just download the mod from [Modrinth](https://modrinth.com/mod/coloredglowlib/versions) or [CurseForge](curseforge.com/minecraft/mc-mods/coloredglowlib/files) and drop it in your `mods` along with [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api). Nothing more. (Your `/mods/` folder is inside `%appdata%` --> `.minecraft/` as you may know)

### Developer
If you want to use this mod in your project you can use the maven repository provided by Modrinth, like so. 

Insert this into your `build.gradle`
```gradle
repositories {
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
        content {
            includeGroup "maven.modrinth"
        }
    }
}

dependencies {
    modImplementation "maven.modrinth:coloredglowlib:<version>"
}
```
You have to change `<version>` to the version of the mod you want to use, generally you should use the latest one. You can check the [versions page](https://modrinth.com/mod/coloredglowlib/versions) on Modrinth to get the version number to use.

You could also put `include "maven.modrinth:coloredglowlib:<version>"` under the `modImplementation` to bundle this lib with you mod (Jar-in-Jar dependency) but it's not recommended yet, since haven't tested it yet.
