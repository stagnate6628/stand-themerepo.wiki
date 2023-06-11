TLDR: Bundle the content 1:1 to Stand's directories. 

A theme requires at minimum a profile. In addition, you may supply
- Headers
- Footers
- Fonts
- Textures/tags/tabs
- Lua Scripts

Themes without any distinctive aspect to them will not be added to the repository. This helps in making the repository easier to maintain.

## Profiles
- Use the latest Tree Compatibility Version (v47 as of 10/6/2023)

- Should be clean and not provide additional functionality outside of customizing Stand (such as user-specific features or disabling controls)

\*Note that it doesn't appear that using the latest tree version matters, but as long as it is pretty recent then the script should not have any issues.

## Header
- If you want Stand to manage headers: Use a `"Custom Header"` folder.

- If you want a lua script to manage headers: Dump "non-standard" files in the root directory of the theme. In the future, they may be a better implementation for this.

- If you do not want a header: do nothing.

## Footer/Subheader
- Must be provided in the root directory of the Theme and can only be drawn using a provided script.

\*.bmp is the common file extension for these files, only affects image quality?

## Font
- Provide `Font.spritefont` (include the name of the font if you want when making a pr)

## Textures/tags/tabs
- If any are missing, their defaults will be used.

## Lua Scripts
- Supply lua scripts that add to the menu's appearance, such as the Pulsive lua.