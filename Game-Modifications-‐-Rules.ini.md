This file allows the modification of some elements of the game engine and in-game mechanics.

These two variables control the in-game zoom level threshholds. Note that zooming will still _behave_ the same regardless of values set (i.e. weapons with higher zooms will zoom out more than ones with lesser zoom levels), but within the constraints set here. The figures are set from the perspective of zooming _in_ rather than zooming out, so a higher number actually zooms closer to the subjects in the game, rather than showing more of the game area.

**ZoomMin** - The minimum zoom value. How far the game can be zoomed _out_. Lower values zoom the view out more, higher values zoom it in more. Default value is 127.

**ZoomMax** - The maximum zoom value. How far the game can be zoomed _in_. Lower values zoom the view out more, higher values zoom it in more. Default value is 260.

Gameplay elements around scientific research can be controlled with the following variables:

**DailyScientistDeathChancePermil** - If the player overworks their scientists by increasing research funding beyond the optimal cost/benefit ratio (specifically for each million credits of funding put in), there is a chance per day of researching they will have lab accidents and die, permanently disadvantaging the player. This variable controls the likelihood of this happening. The most common use case for this variable is to disable scientist deaths by setting to 0. The default value is 20.

**ScientistsPerGroup** - The game splits up the total number of scientists the player has into groups, and awards research progress against each group. Therefore the fewer scientists set per group, the more times this function will iterate against the same number of actual scientists and usually provide a greater amount of overall research to the player. Conversely, increasing the number means fewer iterations of rewarding progress, trending for the player to get less overall research completed during the game. Default value is 4.