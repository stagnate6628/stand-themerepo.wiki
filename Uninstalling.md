# Default Textures/Font
Before uninstalling the script, there are helpers in the script to reset Stand to a "default appearance state" (ProfileHelper>Helpers). They reset headers (Header/Custom Header) and textures/font (Theme/..) folders and reloads them in the menu, effectively using the defaults. But it does not apply the default appearance (because if it were to, then you would lose the state of your active profile). 

Continue to the next section to uninstall the script.

# Uninstalling

Delete `%appdata%\Stand\Lua Scripts\ProfileHelper.lua`

Delete `%appdata%\Stand\Lua Scripts\Lib\ProfileHelperLib.lua`

Delete `%appdata%\Stand\Lua Scripts\store\auto-updater\versions\ProfileHelper.lua.version`

Delete `%appdata%\Stand\Lua Scripts\store\auto-updater\versions\lib\ProfileHelperLib.lua.version`

Delete `%appdata%\Stand\Lua Scripts\resources\ProfileHelper`

**OR**

Delete `%appdata%\Stand`

# Additional Info

Delete downloaded profiles from `%appdata%\Stand\Profiles` as you see fit. Make sure you have a profile available (usually Main) to load and set as active or Stand will force you through the tutorial once you restart the game. 

