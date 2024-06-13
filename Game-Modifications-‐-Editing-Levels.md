Syndicate Wars does not have the original integrated level editor included in the final release version.
However, it is possible to edit levels using fan-made third party tools. Currently there is only one third party editor ([SWInspector](https://github.com/Moburma/SWInspector)), but hopefully more will follow.

# Main Concepts
A final game mission consists of several things:

* A Miss file entry that defines the mission in the campaign, including objectives (win/lose), which new missions are unlocked on completion, and the netscan items in the briefing. It also indicates which map and level files to use
* The .MAD map file for the level. This is shared between all missions on that map and can't be changed, and includes buildings, street lights, etc
* The level file. This contains the placement of all the Things in a level, all the enemies and player characters, the Commands they carry out in the level, and any Items that start on the floor of a level

## Level File Components

A level file comprises of the following:

* **Things**. This is the Bullfrog name for quite literally all the things in a level. All the characters in a level are Things (also known as Peeps at Bullfrog to differentiate from non-character Things), so are the buildings (however, these are stored in the map file, **not** the level file), so are the vehicles, so are the gun emplacements found in levels. Things are stored one after the other in a big block in the level file. Each Thing has a unique ThingOffset value (and also UniqueID value) that sets it apart from the others and is used by the game to know if objectives are met (e.g. to check if a building has been blown up, or a character killed) and assign Commands to characters
* **Commands**.  To make NPCs perform actions in the mission, they are assigned Commands. These consist of a single chain of individual Commands for each character, that the game cascades through until they are all complete. Commands are stored in a long list, chaining to the next Command via the Next value. Command 0 is always the command NONE, i.e. do nothing. If a command has a next value of 0, this means the character's command chain ends there. A character Thing is assigned a command via the ComHead value set for it.

* **Items**. Strictly speaking these are a subset of Things, but they have their own entries in a level file and work somewhat differently in practice. Items include weapons starting on the ground (not carried by a Peep), and all special items such as (Money) Briefcases and Epidermises.  Special items cannot be added to a Peep's inventory, they must always start the level laying on the ground, and must then be picked up by the desired character, if required



