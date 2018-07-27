# Getting Started

### Loading Mods

When *Menagerie* starts running, it looks for content inside a few different folders on your computer, and automatically loads anything it finds. This means that loading a new mod is as simple as dropping it into the right folder -- the game will do the rest.

*Menagerie* looks in two different places for content: the `user://mods/` directory, and the `res://mods/` directory. The **dynamic loading system** also prioritizes them in that order, meaning that if any files in `user://mods/` conflict with files in `res://mods/`, the former will take precedence, just as mod files take precedence over any conflicting files in the main game.

In Godot, `user://` is an alias for the "user directory", while `res://` is an alias for the "resource directory". The actual location of `user://` will depend on your operating system; in Linux, for example, it is:

```text
/home/{yourname}/.local/share/godot/app_userdata/Menagerie/
```

The actual location of `res://` is simply the base directory where the game is installed. This will depend on your game distribution platform; for Steam on Linux, for example, the game is located at:

```text
home/{yourname}/.steam/steamapps/common/Menagerie/
``` 

More info on data paths in Godot is available [in the Godot docs](https://godot.readthedocs.io/en/3.0/tutorials/io/data_paths.html).


### Writing Mods

All content in *Menagerie* starts with a [**data file**](#data-file).