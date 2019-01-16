1. **Install `spicetify-cli`**  
Open Powershell, run following command:
```powershell
iwr "https://raw.githubusercontent.com/khanhas/spicetify-cli/master/install.ps1" | iex
```

2. **Generate config file**, run:
```powershell
spicetify
```

3. Open config file in your editor: `%userprofile%\.spicetify\config.ini`

4. Find `extensions` key, add `webnowplaying.js`
```ini
...
[AdditionalOptions]
...
extensions = webnowplaying.js
```

If you just want WebNowPlaying without changing UI color, CSS, find key `inject_css` and `replace_colors` and set them to `0`.
```ini
[Setting]
inject_css     = 0
replace_colors = 0
```

5. **Apply**
In Powershell, run:
```powershell
spicetify backup apply
```
