# General script troubleshooting

Delete `%appdata%\Stand\Lua Scripts\ProfileHelper.lua`

Delete `%appdata%\Stand\Lua Scripts\Lib\ProfileHelperLib.lua`

Delete `%appdata%\Stand\Lua Scripts\store\auto-updater\versions\ProfileHelper.lua.version`

Delete `%appdata%\Stand\Lua Scripts\store\auto-updater\versions\lib\ProfileHelperLib.lua.version`

Delete `%appdata%\Stand\Lua Scripts\resources\ProfileHelper`

Follow the [installation guide](https://github.com/stagnate6628/stand-profile-helper/wiki/Installation) and try again.

# Theme doesn't look like its preview

Some themes may come with a lua script to draw additional textures. If the theme you downloaded does supply one, make sure the script is loaded; these scripts will be prefixed with '[SPH]'. Even though it should already be enabled with the profile, it may require manual action. Also, you can try to load the profile again as it may not have been properly loaded.

For example if you selected the `Impulse` theme, make sure the `[SPH] Impulse` lua is loaded.

# Downloading issues
It may help to use Cloudflare's DNS service https://developers.cloudflare.com/1.1.1.1/

# Manual downloading
If you do encounter issues with the script and are ultimately unable to resolve them, you may attempt to manually install a theme yourself. The current solution is download the repository as a zip and extracting the relevant contents that you want to the correct path. Some themes may be more tedious than others. Make sure you know what you are doing beforehand.

You can also reference the guide: https://support-docs.stand.gg/installing-themes/

# If all else fails
If you have a reproduceable issue, then you can make an issue detailing how to reproduce the issue. Make sure you provide any relevant info.