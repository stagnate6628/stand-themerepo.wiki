## Direct Installation
https://github.com/stagnate6628/stand-themerepo/releases/download/themerepo/ThemeRepo.pluto

Save the file to `%appdata%\Stand\Lua Scripts` and run it once to finish the initial setup. The script will automatically check for updates daily.

## Manual Installation

You can also download the repository as Zip but you must:
- Drag the `Headers` folder to `%appdata%/Stand/Lua Scripts/resources/ThemeRepo/`
- Drag the `Themes` folder to `%appdata%/Stand/Lua Scripts/resources/ThemeRepo/`
- Drag `headers.txt` to `%appdata%/Stand/Lua Scripts/resources/ThemeRepo/` 
- Drag `themes.txt` to `%appdata%/Stand/Lua Scripts/resources/ThemeRepo/`
- Drag `ThemeRepo.pluto` to `%appdata%/Stand/Lua Scripts/`

If you did everything correct, you should be able to load profiles/themes faster without any additional downloads (in most cases.)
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

This is what the file structure should look like inside the Lua Scripts directory:
```
Lua Scripts/
├─ resources/
│  ├─ ThemeRepo/
│ ThemeRepo.pluto
```

## Troubleshooting 
https://github.com/stagnate6628/stand-themerepo/wiki/Troubleshooting