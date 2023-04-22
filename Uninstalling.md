# Default Textures/Font
Before uninstalling the script, there are utilities in the script to reset Stand to a "default appearance state" (ThemeRepo>Utilities>Reset). They revert to the defaults for that selected item. But it does not apply the default appearance as there is no simple way to do so.

Continue to the next section to uninstall the script.

# Uninstalling

Delete `%appdata%\Stand\Lua Scripts\ThemeRepo.pluto`

Delete `%appdata%\Stand\Lua Scripts\store\auto-updater\versions\ThemeRepo.pluto.version`

Delete `%appdata%\Stand\Lua Scripts\resources\ThemeRepo`

**OR**

Delete `%appdata%\Stand`

# Additional Info

- Delete downloaded profiles from `%appdata%\Stand\Profiles`

- Delete downloaded lua scripts from `%appdata%\Stand\Lua Scripts`

- Ensure that `%appdata%\Stand\Meta State.txt` is set to **Main** or the name of the profile you want to load on inject, IF you downloaded a theme without "Save To Active Profile" enabled. If you skip this step, Stand will automatically create a new profile under the Active Profile and you will be forced to complete the tutorial.
