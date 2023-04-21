A theme requires at minimum a profile. In addition, you may supply
- Headers
- Footers
- Fonts
- Theme Textures/Icons
- Lua Scripts

TLDR: look at how other themes work and copy that. To request a theme to be added, create an issue/pr with the necessary assets or in the discord thread.

## Prelude
Themes in this repository should be unique. Themes without any distinctive aspect to them will not be added to the repository. (In turn which makes the repository easier to maintain.)

## Profiles
Use Tree Compatibility Version 46 (as of 4 / 21 / 2023)

Should be clean and not provide additional functionality outside of customizing Stand (such as user-specific features, disabling controls)

Note that maintaining an updated Tree Compatibility Version doesn't seem to affect relevant command ref's for the most part, but is advised as per Stand documentation.

## Headers
If you want Stand to manage headers: Use a `"Custom Header"` folder.

If you want a lua script to manage headers: Just dump it in the root of the specified Theme.

If you do not want a header: do nothing.

## Footers/Subheaders
Must be provided in the root directory of the Theme and can only be drawn using a provided script.

## Fonts
Provide `Font.spritefont` (include the name of the font if you want when making a pr)

## Themes/Textures/Tabs/Tags
Provide as needed, defaults will be used when not available.

## Lua Scripts
You should only supply lua scripts if they further add to the menu's appearance e.g Pulsive.