# General script troubleshooting

Delete `%appdata%\Stand\Lua Scripts\ProfileHelper.lua`

Delete `%appdata%\Stand\Lua Scripts\Lib\ProfileHelperLib.lua`

Delete `%appdata%\Stand\Lua Scripts\store\auto-updater\versions\lib\ProfileHelperLib.version`

Delete `%appdata%\Stand\Lua Scripts\store\auto-updater\versions\lib\ProfileHelperLib.lua.version`

Delete `%appdata%\Stand\Lua Scripts\resources\ProfileHelper`

Follow the [installation guide](https://github.com/stagnate6628/stand-profile-helper/wiki/Installation) and try again.

# Theme doesn't look like its preview

Some themes may come with a lua script to draw additional textures. If the theme you downloaded does supply one, make sure the script is loaded; these scripts will be prefixed with '[SPH]'. Even though it should already be enabled with the profile, it may require manual action.

For example if you selected the `Impulse` theme, make sure the `[SPH] Impulse` lua is loaded.