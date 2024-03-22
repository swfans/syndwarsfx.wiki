This file allows the modification of some elements of the game engine.

Currently the only variables available are to change the in-game zoom level threshholds. Note that zooming will still _behave_ the same regardless of values set (i.e. weapons with higher zooms will zoom out more than ones with lesser zoom levels), but within the constraints set here. The figures are set from the perspective of zooming _in_ rather than zooming out, so a higher number actually zooms closer to the subjects in the game, rather than showing more of the game area.

**ZoomMin** - The minimum zoom value. How far the game can be zoomed _out_. Lower values zoom the view out more, higher values zoom it in more. Default value is 127.

**ZoomMax** - The maximum zoom value. How far the game can be zoomed _in_. Lower values zoom the view out more, higher values zoom it in more. Default value is 260.