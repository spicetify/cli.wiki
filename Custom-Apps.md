Inject custom apps to Spotify and access them in left sidebar.  
Add your desired custom app folder names in config, separated them by `|` character.  
Example:
```ini
[AdditionalOptions]
...
custom_apps = reddit|yourownapp
```

App folders can be store in:
- `CustomApps`  folder in Home directory:  

|Platform|Path|
|-|-|
|**Windows**|`%userprofile%\.spicetify\CustomApps\`|
|**Linux**|`~/.config/spicetify/CustomApps`<br>or<br>`$XDG_CONFIG_HOME/.config/spicetify/CustomApps/`|  
|**MacOS**|`~/spicetify_data/CustomApps`<br>or<br>`$SPICETIFY_CONFIG/CustomApps`|

- `CustomApps`  folder in Spicetify executable directory.

If there are 2 apps having same name, app in Home directory is prioritized.

I included my own app to demonstrate how to make and inject an app:
- [Reddit](#reddit)

### Reddit
Fetching top 100 Spotify posts in any subreddit. This app has native feels and behavior just like other Spotify apps: you can follow, save, play, open playlist/track/album directly. Moreover, it also can fetch Youtube posts and play them inside Spotify.  

![Reddit](https://i.imgur.com/OTrW2e8.png)

To install, run following commands:
```
spicetify config custom_apps reddit
spicetify apply
```