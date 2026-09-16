The Syndicate Wars port now supports many new configuration values that must be set in the **config.ini** file in the game's root directory. These variables are not present by default, and must be added in by hand using a text editor. They are intended for use by advanced users.

### MouseCapture
Usage: MouseCapture="Never|Always|FullScreen"

e.g. MouseCapture="FullScreen"

The value decides whether the mouse pointer is confined to the game window. Definitive values are `Never` always `Always`. There is additionally `FullScreen` value, which captures the pointer only when the game is not running in windowed mode, and is the default.

### ResGameHi
Usage: ResGameHi="[screen width]x[screen height]x[screen colour depth]"

e.g. ResGameHi="1024x768x8"

Syndicate Wars supports two different screen resolutions, a "high resolution" one that uses the high res art assets for HUD etc, and a low resolution one that uses low res art assets for the HUD. This setting allows changing the high res screen mode to the desired mode. Note that screen resolutions can now be in 16:9 or 4:3 aspect ratios. The game only works in 8 bit colour depth (i.e. 256 colours on screen), but higher bit depths can be set. This is for compatibility with some older graphics cards that cannot draw the screen properly in 8 bit mode, so try this if you experience issues with corrupt graphics.

Note that higher resolutions than 640 x 480 are somewhat experimental at this point in development, so may result in graphical glitches and misaligned HUD elements. Resolutions beyond 1080p (1920 × 1080) do not work at all due to limitations of how the game engine works.

The screen mode can be set either from the Visual Depth options screen in the main menu, or by pressing F8 on the keyboard in-game.

### ResGameLo
Usage: ResGameLo="[screen width]x[screen height]x[screen colour depth]"

e.g. ResGameLo="320x200x24"

The low resolution screen mode to use. This mode uses the low resolution art assets, so there is little reason to change it. What the setting is most useful for is to change the screen bit depth for compatibility with older graphics cards. Try setting this to 24 bit if you have issues with a corrupt screen in-game.

### ResMenu
Usage: ResMenu="[screen width]x[screen height]x[screen colour depth]"

e.g. ResMenu="640x480x8"

The screen mode to use for the "projector" main menus. Note that changing this is entirely preliminary, and all objects currently do not scale correctly at resolutions higher than the default 640 x 480. The main use of the setting currently is to change the screen bit depth for compatibility with older graphics cards. Try setting this to 24 bit if you have issues with a corrupt screen in-game.

### ResFMVVidHi
Usage: ResFMVVidHi="[screen width]x[screen height]x[screen colour depth]"

e.g. ResFMVVidHi="640x480x8"

Sets the screen mode for the high resolution FMVs. These are the ones seen on completion or failure of a level. They are intended to run in 640 x 480 mode, but can be upscaled using this setting. The main use of the setting currently is to change the screen bit depth for compatibility with older graphics cards. Try setting this to 24 bit if you have issues with a corrupt screen in-game.

### ResFMVidLo
Usage: ResFMVVidLo="[screen width]x[screen height]x[screen colour depth]"

e.g. ResFMVVidLo="320x200x8"

Sets the screen mode for the low resolution FMVs. This includes the intro FMV and end sequences for the game. They are intended to run in 320 x 200 mode, but can be upscaled using this setting. The main use of the setting currently is to change the screen bit depth for compatibility with older graphics cards. Try setting this to 24 bit if you have issues with a corrupt screen in-game.
