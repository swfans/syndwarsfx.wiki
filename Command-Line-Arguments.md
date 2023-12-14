The fan port adds several new command line arguments, and changes the syntax of some existing ones:

**-H** - Start the game in High res mode (if using **-m **argument)

**-m [campaign number],[mission index number]** - start the game directly in the specified mission with default weapon loadouts. Note this has changed syntax from the original game and now needs the desired campaign number added as well. 0 = Eurocorp campaign, 1 = Church of the New Epoch, 2 = Unguided. Example: -m 1,48 - loads mission index 48 in the Church of the New Epoch campaign, which is actually the first mission of that campaign. Note also a **space** is now needed after the **m**, unlike the original game which required no space.

**-t** - Execute self-tests (developers only)

**-u** - Set player username. This will load existing saved preferences under that username to import settings like key bindings, deep radar and audio settings on game start (using -m argument)
