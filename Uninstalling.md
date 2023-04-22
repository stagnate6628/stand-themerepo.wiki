# Default Textures/Font
Before uninstalling the script, there are utilities in the script to reset Stand to a "default appearance state" (ThemeRepo>Utilities). They revert to the defaults for that selected action. But it does not apply the default appearance (because if it were to, then you would lose the state of your active profile). 

Continue to the next section to uninstall the script.

# Uninstalling

Delete `%appdata%\Stand\Lua Scripts\ThemeRepo.lua`

Delete `%appdata%\Stand\Lua Scripts\store\auto-updater\versions\ThemeRepo.lua.version`

Delete `%appdata%\Stand\Lua Scripts\resources\ThemeRepo`

**OR**

Delete `%appdata%\Stand`

# Additional Info

- Deleted downloaded profiles from `%appdata%\Stand\Profiles`

- Deleted downloaded lua scripts from `%appdata%\Stand\Lua Scripts`

- Ensure that `%appdata%\Stand\Meta State.txt` is set to **Main** or the name of the profile you want to load on inject, IF you downloaded a theme without "Save To Active Profile" enabled. If you skip this step, Stand will automatically create a new profile under the Active Profile and you will be forced to complete the tutorial.
