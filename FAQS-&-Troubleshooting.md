### How do I beat mission X?

For a full walkthrough of the game, see [here](http://syndicate.lubiki.pl/swars/html/swars_levels.php).

### I can't start a multiplayer game

Multiplayer mode is not yet implemented.

### I can't configure my joystick

Joystick controls are not yet implemented.

### When I run the game I get a dark/corrupt screen

This is a known issue on older graphics cards that do not correctly support 8 bit screen modes. To work around this, try setting the game to use 24 bit screen modes instead. To do this, add the following to the **config.ini** file in the game's root directory using a text editor. Make sure to remove any duplicates of these lines you may have already added:

_ResGameHi="640x480x24"_

_ResGameLo="320x200x24"_

_ResMenu="640x480x24"_

_ResFMVVidHi="640x480x24"_

_ResFMVidLo="320x200x24"_

### The backslash (`\`) key to group units does not work

This seems to be an issue with some non-standard keyboards (for example Logitech G910). Try binding the control to a different key (e.g. Left Shift)

### When I bind actions to certain new keys, I get unexpected behaviour

This is a limitation of the original game. While it allows the player to rebind many actions, in fact a large number of keys are already hardcoded to certain engine features.

### In-game I have no music
This is a common issue caused by installing the game from an iso image mounted in a virtual drive. While this is supported, you must choose not to install the music as the ripper tool will fail, and instead you should rip the audio tracks manually yourself to a directory called Music in the root of the install directories. The ripped tracks need to be in Ogg Vorbis format, with the file names **track_1.ogg**, **track_2.ogg**, and **track_3.ogg**.

### I don't like waiting for the menus to draw, can I skip this?
Yes, press the space bar to skip drawing. If you don't want to wait for them at all, go to the Visual Depth menu and set the Projector Speed to Fast

### I can't see inside buildings/buildings are blocking my view
There are two ways to assist with this. Firstly try setting Deep Radar to On in the Visual Depth menu. This will make buildings that would occlude the view of the player characters transparent. You can also toggle this on and off in game by pressing CTRL+F6. To actually see inside buildings, hold down the B key on the keyboard. This makes buildings invisible when held, allowing to clearly see enemies inside of a building. Try using the appropriate mist slider setting if you want to get the drop on enemies in hard to see places.

### What is a "Mortal Game"?
This is essentially a so-called 'iron man' mode that was present in the original game, but is buggy and poorly explained. In this mode the player cannot manually save the game, instead an auto save is updated once a mission has been beaten (or failed). Failing a mission results in the Mortal Game save being deleted! 

To start a new Mortal Game, it's recommended to log into the game as usual and choose which campaign to play, set any desired options, and then go to the File Storage menu and choose "New Mortal Game" from the bottom of the screen. This will put the game into Mortal Game mode. You will no longer see the File Storage menu to save after this is enabled. The game will save progress automatically and the player just needs to Logout when done (or they fail their current campaign). To continue a Mortal Game, go to the File Storage or the initial Resume Saved Game menu options and there is a special one off save below the list with M in front of it. Click on this to resume the Mortal Game. This mode should only be attempted by expert players.

Note that currently there are issues with corrupted Mortal Game saves leftover from the original DOS game, so it's not recommended to play in this mode yet.