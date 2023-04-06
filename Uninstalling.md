# Default Textures/Font
Before uninstalling the script, there are helpers in the script to reset Stand to a "default appearance state" (ThemeRepo>Helpers). They reset headers (Header/Custom Header) and textures/font (Theme/..) folders and reloads them in the menu, effectively using the defaults. But it does not apply the default appearance (because if it were to, then you would lose the state of your active profile). 

Continue to the next section to uninstall the script.

# Uninstalling

Delete `%appdata%\Stand\Lua Scripts\ThemeRepo.lua`

Delete `%appdata%\Stand\Lua Scripts\Lib\ThemeRepoLib.lua`

Delete `%appdata%\Stand\Lua Scripts\store\auto-updater\versions\ThemeRepo.lua.version`

Delete `%appdata%\Stand\Lua Scripts\store\auto-updater\versions\lib\ThemeRepo.lua.version`

Delete `%appdata%\Stand\Lua Scripts\resources\ThemeRepo`

**OR**

Delete `%appdata%\Stand`

# Notes

Delete downloaded profiles from `%appdata%\Stand\Profiles` as you see fit. Make sure you have a profile available (usually Main) to load and set as active or Stand will force you through the tutorial once you restart the game. 

