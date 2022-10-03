# Welcome to the SimCoast wiki!

## Overview
### Purpose of the Project
SimCoast is a research project that aims to develop a simulation video game teaching tool that focuses on teaching the public about coastal recession caused by the human activity-accelerated coastal erosion. 
The game draws upon data and published research to create game mechanics that mimic real-world events.
### General Project Structure
The main game loop takes place in start_map.tscn, more specifically the process() function within start_map.gd.
The game makes use of numerous singletons to perform the desired actions required to make the game work correctly. 
The list of implemented singletons can be found within Project/Project Settings/AutoLoad. The singletons are instantiated in a top-down fashion, which is important when considering that some lower-level singletons depend on the instantiation of higher-level singletons.
One of the most important singletons is Global.gd.
Almost all scripts make use of this singleton. It acts as the location of global variables that need to be accessed by multiple functions, such as TileMap.
The most basic object in SimCoast is the Tile. A tile has numerous member variables and associated functions that store and manipulate the state of the tile. Each tile can also have geometric objects that represent terrain or buildings, which is drawn using TileCube.gd.
A collection of tile objects make up the game map (the city), which is represented as TileMap within Global.gd.
Generally speaking, most functions outside of the main game loop either update the game state or update graphics. The process() function (which, again, is known as the main game loop) makes calls to functions that handle game state or graphics updates. These functions then call individual singletons to handle the desired work. In this way, everything becomes modular.

