# General script troubleshooting

Delete `%appdata%\Stand\Lua Scripts\ThemeRepo.pluto`

Delete `%appdata%\Stand\Lua Scripts\store\auto-updater\versions\ThemeRepo.pluto.version`

Delete `%appdata%\Stand\Lua Scripts\resources\ThemeRepo`

Follow the [installation guide](https://github.com/stagnate6628/stand-themerepo/wiki/Installation) and try again.

# Theme doesn't look like its preview

Some themes may come with a lua script to draw additional textures. If the theme you downloaded does supply one, make sure the script is loaded; these scripts will be prefixed with '[ThemeRepo]'. These should already load with the profile so you may need to manually load the profile again.

For example if you selected the `Impulse` theme, make sure the `[ThemeRepo] Impulse` lua is loaded.

# Header doesn't look like its preview

This only applies for animated headers as static headers should work just fine...

It may help to change the Frame Interval if you want to adjust the rate of the animation.

# Downloading issues
It may help to use Cloudflare's DNS service https://developers.cloudflare.com/1.1.1.1/.

# Manual downloading
If you do encounter issues with the script and are ultimately unable to resolve them, you may attempt to manually install a theme yourself. The current solution is download the repository as a zip and extracting the relevant contents that you want to the correct path. Some themes may be more tedious than others. Make sure you know what you are doing beforehand.

You can also reference the guide: https://support-docs.stand.gg/installing-themes/

# If all else fails
If you have a reproduceable issue, then you can make an issue detailing how to reproduce the issue. Make sure you provide any relevant info.