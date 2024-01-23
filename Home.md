# Welcome to the SimCoast wiki!

## Overview
### Purpose of the Project
SimCoast is a research project that aims to develop a simulation video game teaching tool that focuses on teaching the public about coastal recession caused by the human activity-accelerated coastal erosion. 
The game draws upon data and published research to create game mechanics that mimic real-world events.
### General Project Structure
The main game loop takes place in start_map.tscn, more specifically the _process()_ function within `start_map.gd`.
The game makes use of numerous singletons to perform the desired actions required to make the game work correctly. 
The list of implemented singletons can be found within `Project/Project Settings/AutoLoad`. The singletons are instantiated in a top-down fashion, which is important when considering that some lower-level singletons depend on the instantiation of higher-level singletons.

One of the most important singletons is `Global.gd`.
Almost all scripts make use of this singleton. It acts as the location of global variables that need to be accessed by multiple functions, such as _TileMap_.

The most basic object in SimCoast is the _Tile_. A tile has numerous member variables and associated functions that store and manipulate the state of the tile. Each tile can also have geometric objects that represent terrain or buildings, which is drawn using `TileCube.gd`.
A collection of tile objects make up the game map (the city), which is represented as _TileMap_ within `Global.gd`.

Generally speaking, most functions outside of the main game loop either update the game state or update graphics. The _process()_ function (which, again, is known as the main game loop) makes calls to functions that handle game state or graphics updates. These functions then call individual singletons to handle the desired work. In this way, everything becomes modular.

### E/R Diagram
This E/R Diagram was created during Fall 2022. It visualizes many of the interactions between SimCoast's various systems. 
![ER Diagram](https://github.com/daltoncravens/SimCoast/blob/main/SimCoast%20ER%20Diagram.png)

## Setup Process
The Godot engine is very lightweight and portable, so setup for this project is correspondingly simple: 
1. Download the Godot Engine, LTS version 3.5.3, **without C# support**.
    * [Windows Version](https://godotengine.org/download/3.x/windows/)
    * [Linux Version](https://godotengine.org/download/3.x/linux/)
    * [MacOS Version](https://godotengine.org/download/3.x/macos/)
2. Extract the downloaded zip file to your desired install location. It should contain only two files: an exe and a command script. 
3. Clone the SimCoast repository to your desired repository location, not necessarily the same as your Godot install location. 
4. Run the Godot application. For example, on Windows with the most recent version as of now, run the file `Godot_v3.5.3-stable_mono_win64.exe`.
5. On the Godot splash screen, click the 'Import' button.
6. Browse to the `project.godot` file found in your now-local SimCoast repository clone--this is what allows your SimCoast repository to be far away from your Godot installation.
7. Import the project using the `project.godot` file.
8. At this point, Godot _should_ automatically open the project in 'Edit' mode. This will automatically import all of the required assets. If that does not happen, return to the splash screen and open SimCoast in 'Edit' mode manually so the import still happens. The game will **not** run unless this initial import is completed.
9. Close the 'Edit' mode with `ctrl-shift-q` or by navigating to `Project > Quit to Project List`.
10. Open SimCoast in 'Run' mode to verify that all assets have been properly imported.
11. If you see a screen that looks something like the below, then you are done!
![image](https://user-images.githubusercontent.com/62034641/193499034-2a0af43a-c75d-4d52-aa3f-6d46a03c1444.png)

### Troubleshooting
If you are encountering an issue, try uninstalling and reinstalling Godot--making _sure_ to use the right version. When writing this setup documentation I encountered an issue with Godot 3.3 that was resolved upon upgrading to Godot 3.5. 

As a reminder, we have now moved _away from Mono_, which is a build tool that would allow Godot to support C#. We used to use this version, but since SimCoast doesn't actually include any C# code we don't need Mono. This should eliminate a lot of build errors, since Godot without C# support can build on its own with no external tooling.




