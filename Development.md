The original-Amidst wiki documents:

* [Setting up the Environment](https://github.com/toolbox4minecraft/amidst/wiki/Setting-up-the-Environment)
* [Building from source code](https://github.com/toolbox4minecraft/amidst/wiki/Building-from-Source-Code)

The parts you wish to modify in Amidstest are probably simple, however the the codebase is quite complicated due to the original Amidst codebase and Amidstest remaining compatible with Minecraft, so finding the part you want to change might have you tearing your hair out. Never fear...


## Adding new mapgens
*&lt;to document>*

[A commit which provides a working example of adding a mapgen](https://github.com/Treer/amidstest/commit/4ac5660fded3553230da6173efa40e39aa603879)


## Adding new built in biomes
*&lt;to document>*

* [A commit which adds a simple hard-coded biome (Ethereal)](https://github.com/Treer/amidstest/commit/db3996bd16de4d75897e2bbcab345dc0c4b3d5ad)
* [A commit which adds a more complex biome (MineClone2)](https://github.com/Treer/amidstest/commit/9c6525feb0b2deb95eb7bafec762291d40351d9c)


## Reading noise params, player positions etc from worlds 
map_meta.txt is just sitting there begging for Amidstest to utilize it.

This is an important feature, but selecting game profiles are part of the complex original Amidst code, so extending that will be harder than just jumping in and starting hacking.

Some relevent stubs:

    amidstest/src/main/java/amidst/minetest/file/directory/MinetestDirectory.java
    amidstest/src/main/java/amidst/minetest/file/MinetestInstallation.java
    amidstest/src/main/java/amidst/minetest/MinetestLauncherProfile.java



## Adding features to Voronoi diagram
The Voronoi window should really be turned into an editor, with node dragging, color selection, and export functionality. I don't have time tho.

*&lt;to document>*
