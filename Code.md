# Title Screen 

## startMenu.gd
`startMenu.gd` holds the main framework of the title screen/start menu. It contains mainly node signal functions that react upon being pressed/changed/toggled when pressing the buttons on the start menu. 
* _Audio_: There are 3 different audio buses: master, music, and sound effects (SFX). Each are a slider in the options menu that can be changed to adjust a specific sound’s volume. Each sound can also be toggled to mute that sound entirely
* _Quit Button_: When pressed the game will be closed
* _New Game Button_: When pressed, the game will transition to a to the game screen scene (`start_map.tscn`) 
* _Load Game Button_: When pressed, the player will be prompt with a window to choose from save files and then when a file is selected there will be a transition to the game screen loaded with the save file contents. 

## OptionsMenuPopup.gd
Upon clicking the options button, the user can edit the volume or choose to fullscreen the game as options.

## LoadGamePopup.gd
`LoadGamePopup.gd` holds all the content for handling the opening the window prompt for choosing files and then transitioning to the game scene.

# Data Structures and Objects

## Tile
Tiles represent each individual square on the SimCoast map. Tiles have a large number of member variables to keep track of their status (such as zoning, buildings, utilities, height, water, etc…). The following are the current member variables:
* _i_ and _j_ - position of the tile on the map. (0,0) is the top-most tile on the map. _i_ increases towards the right side of the map, whereas _j_ increases towards the left.
* _baseHeight_ - the land height of the tile
* _waterHeight_ - the height of the water on the tile
* _base_ - indicates the type of base of the tile (dirt, sand, ocean, rock)
* _zone_ - indicates the zoning type on the tile (or lack thereof)
* _inf_ - indicates what is on the tile (nothing, road, building, trees, etc…)
* _cube_ - a Area2D node that represents the “physical” tile. See [Tile Cube](#Tile-Cube) for more details
* _data_ - an array of 5 values that keep track of building/population status
    * _[0]_ - number of houses present on the tile
    * _[1]_ - maximum number of houses the tile can hold
    * _[2]_ - number of people living on a tile
    * _[3]_ - maximum number of people the tile can hold
    * _[4]_ - the status of the tile
        * _0_ - unoccupied
        * _1_ - occupied
        * _2_ - damaged
        * _3_ - severe damage
        * _4_ - abandoned
* _utilities_ - boolean value that indicates whether the tile has utilities

Tile objects also have a large number of member functions. These functions are self-explanatory as they are “getters” and “setters” and thus need no explanation.

## Tile Cube
Tile Cube represents the Tile as it appears on the screen as is responsible for drawing the Tile to the screen. The most important functions are:
* _draw_ - draws the tile (base and water) and any objects on the tile to the screen

# Gameplay Flow

## Global.gd
`Global.gd` is a singleton that is one of the first loaded singletons. Like other singletons, `Global.gd` can be accessed with any other scripts. `Global.gd` contains constants for key elements of SimCoast gameplay:
* _MAP_EDGE_BUFFER_ - sets how far the camera can go beyond the map
* _TILE_WIDTH_ - how wide tiles are for drawing purposes
* _TILE_HEIGHT_ - how tall tiles are for drawing purposes
* _MAX_HEIGHT_ - maximum vertical height for any tile
* _MIN_MAP_SIZE_ - minimum map size
* _MAX_MAP_SIZE_ - maximum map size
* _MAX_CONNECTION_HEIGHT_ - largest amount of height difference allowed to consider tiles connected to one another.
* _TICK_DELAY_ - time between ticks

`Global.gd` also initializes and stores the _TileMap_ for SimCoast. This is the representation of the entire map. _TileMap_ is a 2D array whose entries are Tiles. As `Global.gd` is a singleton, this _TileMap_ can be accessed in other scripts to update the game states, draw it to the screen, etc.
Other values stored in `Global.gd` include the current _mapTool_ selected (see User Input), the current oceanHeight, and values for drawing and rotating the map.

## Start_Map.gd
Start_Map.gd is the heart of the main gameplay in SimCoast. Start_Map.gd handles several things:
* Initializing the camera in initCamera()
* Handling user input in _unhandled_input(event) (see [User Input](#User-Input) section for details)
* Updating the game state and graphics at a set tick rate (see [Updating Graphics](###Updating-Graphics) and [Updating Game State](#Updating-Game-State))

### User Input
User input is handled in __unhandled_input(event)_ in `start_map.gd`. 
* If the input is a click, the Tile clicked on is selected and depending on the current map tool selected, the game state is updated appropriately.
* If the input is a valid key press, the corresponding action is taken (for instance, pressing “z” will calculate flood and erosion damage.
* If the input is simply mouse motion, the tile hovered over will have its information displayed on the HUD.

### Ticks
SimCoast works off of ticks that occur at a fixed rate. These ticks are kept track of in __process(delta)_ in `start_map.gd`. Essentially, there is a timer (_TICK_DELAY_) that reduces with the time passed. When this timer reaches 0, a tick occurs, updates occur (_update_game_state()_, _update_graphics()_), and the timer is reset. If the game is paused, the timer does not decrement. If fast forward is enabled, the tick delay is reduced causing faster ticks.

### Updating Game State
_update_game_state()_ is a function called in __process(delta)_ in `start_map.gd`. This function calls functions from various other singletons that specifically focus on updating one aspect of the game state. The following are the current update functions:
* _UpdateWaves.update_waves()_ - calls the _update_waves()_ function of the singleton _UpdateWaves_. This function slowly increases and decreases the water level of the ocean, leading to waves being generated.
* _UpdatePopulation.update_population()_ - calls the _update_population()_ function of the singleton _UpdateWaves_. This function determines whether buildings will be built on zoned land and whether or not people will move in/out of said buildings.
* _Econ.collectTaxes()_ - calls the _collectTaxes()_ function of the singleton _Econ_. This function determines the amount of money the player will collect in taxes from zoned tiles and adds it to their funds.

### Updating Graphics
_update_graphics()_ is a function called in __process(delta)_ in `start_map.gd`. This function simply calls _UpdateGraphics.update_graphics()_. This function calls _update()_ on the cube member variable of every Tile in the _TileMap_. This triggers every Tile to be redrawn. As the graphics update occurs after the game state update, the tiles are drawn to reflect any new changes.

## Achievement Menu 
The achievement scene looks more complicated than it is. Besides the BG and title, most of the information is stored in a VBox container called achievements. This will always hold 4 things, the Label that says unlocked, the HBox for unlocked achievements, the Label that says locked and HBox that stores locked achievements. The HBox’s are empty at first. 

### AchievementMenu.gd 
On _ready() we get all of the locked and unlocked achievements. We loop over these lists and at the beginning and after every 3 achievements, we create a new VBox Container that is what actually stores the achievement icons. We add a control node at the beginning, for spacing, and then populate it with the next 3 achievements. The VBox is added to the respective HBox for locked or unlocked achievements and then we work on populating the next one. Achievement.gd contains the code for updating the fields in the Achievement.tscn. 

### Achievement Popups 
The code that handles an achievement popup is found in Overlay.gd. The Overlay.tscn just contains it’s animation player to play the fade animation and the OverlayControl that we can control the modulate of to create the fade in and out effect. OverlayPopup.gd is responsible for updating the values in the icon. 

### Overlay.gd 
Handles the fading in of the mission complete notification. AchievementPop() is called whenever an achievement is complete. This creates a new popup object and stores it in OverlayControl with it’s visibility off and we store the name of the object in the queue. Once the animation is about to start playing, we call animationStart which will turn the first node in the queue visible and play the fade in effect (which modifies the modulate of the OverlayControl). At the end we call animationEnd 