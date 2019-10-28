Open Powershell, run following commands, one by one:
```powershell
Invoke-WebRequest -UseBasicParsing "https://raw.githubusercontent.com/khanhas/spicetify-cli/master/install.ps1" | Invoke-Expression
spicetify
spicetify config extensions webnowplaying.js
```

If you just want WebNowPlaying without changing UI color, CSS, run this:
```powershell
spicetify config inject_css 0 replace_colors 0
```

Finally, run:
```powershell
spicetify backup apply
```