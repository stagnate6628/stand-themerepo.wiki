A theme requires at minimum a profile. In addition, you may supply
- Headers
- Footers
- Fonts
- Theme Textures/Icons
- Lua Scripts/Dependencies

TLDR: look at how other themes work and copy that. To request a theme to be added, create an issue/pr with the necessary assets.

## Prelude
Themes are unique customizations that allow Stand to adopt unique user interfaces. Therefore, themes should be elegant and exciting for the end-user. Themes without any distinctive aspect to them should not and will not be added to the repository. 

## Profiles
Use Tree Compatibility Version 44
Should be clean and not provide additional functionality outside of customizing Stand

## Headers
If you want Stand to deal with it: Use a Custom Headers folder.
If you want a lua script to deal with it: Just dump it in the root of the specified Theme.
If you want no header, do nothing.

## Footers/Subheaders
Must be provided in the root directory of the Theme.

## Fonts
Provide `Font.spritefont` (include the name of the font if you want when making pr/issue)

## Themes/Textures Folder
Provide as needed, defaults will be used when not available.

## Lua Scripts/Dependencies
Lua Scripts-scripts that draw footers/subheaders
Dependencies-scripts that come with a theme that provide additional functionality (e.g InfOverlay)