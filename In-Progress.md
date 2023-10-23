# NPC System 
The NPC system is used to store and modify all the information on the NPCs within the game. It also connects to other systems in the game in order to become interactive.\ 

## NPC.gd 
This is a class for the NPC object. It has an ID, name, type, two file paths to its respective dialogue JSON files, and a dialogueSystem object. This information is stored for each NPC. 

## NPCOrganizer.gd 
This is where all the NPC objects are stored. It stores a Dictionary that maps unique IDs to NPC objects. This way every NPC can be quickly accessed using its ID without directly manipulating the object. The _ready() function initializes all the NPCs using the addNPC function. There are also functions for getting the number of NPCs, printing the names of all NPCs, deleting, and setting names. Finally, the function dialogueTrigger() passes in an NPC ID and triggers its dialogue sequence.  

## NpcObserver.gd 
This observer will be notified by an event given by the NPC name. This will trigger the corresponding dialogue sequence. 

# Dialogue System
The dialogue system is used to access the dialogues between an NPC and the player. It selects an NPC sequence based on the player’s choice. 

## Elements
### NPC_CONV and PLAYER_CONV
Dictionaries that contain the NPC dialogue sequence and the player dialogue sequence respectively. They are created through json files that contain two properties: dialogue and next dialogue. The dialogue is in the form of a string and it is the possible sentence that a NPC/player can say. The next dialogue is of type int and it points to the index of the dialogue that follows the current dialogue. 

## Functions
### _init() 
Initializes the dialogue system for a certain NPC-player combination and parses the json files into NPC_CONV and PLAYER_CONV.

### get_next_dialogue()
Determines the current dialogue that needs to be displayed, either from the NPC or the player.

### nextNPCLine(d)
Given a dialogue string, it determines if the player has chosen a dialogue sequence and it gets the next NPC dialogue.

### dialogueSequence(n)
Given a number, it picks the next dialogue sequence to be displayed. 
