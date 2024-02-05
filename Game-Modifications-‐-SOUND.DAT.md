Syndicate Wars uses a very similar file format to other mid '90s Bullfrog games to store its sound effects. These are found in the file SOUND.DAT, and it consists of all the game's constituent .wav sound effect files joined together, along with several tables of data logging the sound files' original filenames, and positions in the files. SOUND.DAT files actually changed massively between the game's releases, with innocuous regional releases often having very different sound effects across the board.

The fan port now has tooling to allow customisation of these files, so users can create a SOUND.DAT that mixes and matches sounds from specific versions to their taste.

The other crucial part of how SOUND.DAT works is the long table of entries inside to mark which file is where in the index order of the file. Each "slot" in this index has a specific role in the game, and is not arbitrary. As an example, the fifth entry in the SOUND.DAT is the sound effect played when a plasma lance weapon is fired. Therefore, any sound effect could be put into this or other slots and it will be heard in-game for whatever the intended event was for that sound slot.

## Custom Sounds - Preparation

To begin customising the sounds in the game, you will need two things:
1. The SndBanker tool from [this repository](https://github.com/swfans/sndbanker) (you will need the compiled binary release, not the source, unless you want to compile yourself)
2. The contents of the [Swars SFX repository](https://github.com/swfans/swars-sfx)

Download both the above, and place the SndBanker tool inside the "sound" folder of the swars sfx repository saved files (i.e. in the same directory as the filelist_XXX.txt files).

## Custom Sounds - Creating a sound set

Once you have the above complete, you can begin creating a custom SOUND.DAT. Start with the existing sound.dat that most closely matches your desired state (e.g. if you want English language with version 1 sounds, create a copy of **filelist_eng.txt** and use that as a base template).  Decide what sounds from which version(s) you want to include, and find their .wav filenames and locations. For example, if you wanted to add the extra police speech lines from the Beta demo, you want to check the file **filelist_beta_demo.txt** which will have the extra sounds **in_game_speech_eng/LEVEL008.WAV** and **in_game_speech_eng/LEVEL009.WAV** listed. Add these to the same line numbers (181 and 182) in your new sound .txt file, removing the NULL entries currently there. 

Note the first line of the file is merely a descriptor, use this to leave a note as to the purpose of the file (e.g. "English with cut sounds").

## Custom Sounds - Running SndBanker

Once you've added or removed the sounds from the text file list as per preference, it's now time to build a new SOUND.DAT. In a command prompt or terminal, depending on operating system, navigate to the directory SndBanker was saved in. Then run 

**sndbanker.exe -o SOUND.DAT .\filelist_mine.txt**

Where "filelist_mine.txt" should be replaced with the filename of the .txt file you created in the step above. Note this needs to include the path to the file, you will still need to precede it with ".\" if it is in the current directory. If the file was created correctly, you should now have a new SOUND.DAT file created in the directory. Copy this file and overwrite the existing one in the game's sound/ folder. If you want to go back to the game's original sounds, then just overwrite it with the SOUND.DAT from the original game CD.

## Game version sound differences

There are surprising variations in sound effects between the different versions of the game. These can be broadly classified into two main versions of the sound effects files:

### Version 1

This is the first release of the game, sound effects-wise. This has the original sound effects for e.g. the electron mace weapon. It is missing the mech growling sound.

* English
* Italian
* Spanish
* Swedish

### Version 2

The second version of the game, sound effects-wise. This updates many menu and some weapon sound effects, most notably the electron mace. There is now a sound effect for the moon mech.

* French
* German
* Japanese

### Beta Demo

This early demo of the game features a third set of sound effects, including different menu and Arkanoid bonus game sounds. Most interestingly it also features cut extra lines for policemen - "go about your business," and "nothing to see here". 
It also features so-called "spot effects," atmospheric sounds that would play randomly in-game. These were removed and do not work after this version of the game.
