## Direct Installation
https://github.com/stagnate6628/stand-themerepo/releases/download/themerepo/ThemeRepo.pluto

Save the file to `%appdata%\Stand\Lua Scripts` and run it once to finish the initial setup. The script will automatically check for updates daily.

## Manual Installation

- First open a file explorer window at `%appdata%/Stand/Lua Scripts`

- Drag `ThemeRepo.pluto` 

- Make a folder called "ThemeRepo" in `%appdata%/Stand/Lua Scripts/resources/`.

\*If you do not see a "resources" folder, then create it.

- Drag all folders (except previews) and text files into the folder.

If you did everything correct, you should be able to load profiles/themes faster without any additional downloads (in most cases.)

This is what the file structure should look like inside the Lua Scripts directory:
```
Lua Scripts/
├─ resources/
│  ├─ ThemeRepo/
│ ThemeRepo.pluto
```
## 
This is what the file structure should look like inside the resources directory:
```
ThemeRepo/
├─ Headers/
│  ├─ some
│  ├─ headers
│  ├─ go
│  ├─ here
├─ Themes/
│  ├─ some
│  ├─ themes
│  ├─ go
│  ├─ here
├─ headers.txt
├─ themes.txt
```