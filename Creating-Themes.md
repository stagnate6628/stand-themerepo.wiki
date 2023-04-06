A theme requires at minimum a profile. In addition, you may supply
- Headers
- Footers
- Fonts
- Theme Textures/Icons
- Lua Scripts/Dependencies

TLDR: look at how other themes work and copy that. To request a theme to be added, create an issue/pr with the necessary assets or in the discord thread.

## Prelude
Themes in this repository should be unique. Themes without any distinctive aspect to them will not be added to the repository. (In turn which makes the repository easier to maintain.)

## Profiles
Use Tree Compatibility Version 45 (as of 4 / 6 / 2023)

Should be clean and not provide additional functionality outside of customizing Stand (such as user-specific features, disabling controls)

## Headers
If you want Stand to manage headers: Use a Custom Headers folder.

If you want a lua script to manage headers: Just dump it in the root of the specified Theme.

If you do not want a header: do nothing.

## Footers/Subheaders
Must be provided in the root directory of the Theme and can only be drawn using a provided script.

## Fonts
Provide `Font.spritefont` (include the name of the font if you want when making a pr)

## Themes/Textures Folder
Provide as needed, defaults will be used when not available.

## Lua Scripts/Dependencies
Lua Scripts-scripts that draw footers/subheaders for that profile only. They can also download files not found in the repository.

Dependencies-scripts that come with a theme that provide additional functionality (e.g InfOverlay). These are usually lua scripts that aren't tied to a specific theme and can be used across different profiles.