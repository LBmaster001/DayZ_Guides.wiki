# PBO
A PBO is a collection of files like a Zip file.

It can contain any file you want. Most commonly it contains configs, scripts 3D Models, translations, gui layout files or images

Every PBO has a Prefix, which can be specified when packing the PBO. The prefix is used in the internal filesystem and important when you want to load scripts or images from a certain PBO. Understanding how the filesystem in DayZ works is crucial for understanding why some files are not found or loaded

# Prefix
A PBO prefix can be anything you like and is a property added to the PBO file when it is packed. I recommend setting the prefix of your PBO to the same name as the packed pbo and the source folder of your PBO.

Example:
You want to make a PBO with your Server Logo

This is the file structure of the mod:
```
- P:
    - ServerLogo
        - gui
            - images
                - serverlogo.paa
        - config.cpp
    - Othermod1
    - Othermod2
```

The prefix of your PBO should then be `ServerLogo` and the resulting PBO should be named `ServerLogo.pbo`. I would discourage you from using prefixes with a `/` or `\` in the name, because it will make things more complicated.

When you open the PBO with a PBO Management tool, you will notice, that the path to the serverlogo.paa is `gui/images/serverlogo.paa`. This is the path **without** the prefix. The prefix will be added to the front of the path when the PBO is loaded by DayZ to then result in the full path `ServerLogo/gui/images/serverlogo.paa`, which is the path you would need to specify in a config file. 

How to pack a PBO and set the prefix is explained here

# Mod
A mod can be various different things and in a given context, the meaning my vary a bit

- Some people say a mod is a collection of PBOs ready to be uploaded to the Steam Workshop
- A Mod sometimes can also be just the raw files needed to create a PBO
- Sometimes a mod is the same as just a single PBO

In general, mods often relate to PBOs being loaded by the Game.