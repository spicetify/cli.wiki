Inject custom apps to Spotify and access them in left sidebar.  
Add your desired custom app folder names in config, separated them by `|` character.  
Example:
```ini
[AdditionalOptions]
...
custom_apps = reddit|yourownapp
```

App folders can be stored in:
- `CustomApps` folder in Home directory:  

|Platform|Path|
|-|-|
|**Windows**|`%userprofile%\.spicetify\CustomApps\`|
|**Linux**|`~/.config/spicetify/CustomApps`<br>or<br>`$XDG_CONFIG_HOME/spicetify/CustomApps/`|  
|**MacOS**|`~/spicetify_data/CustomApps`<br>or<br>`$SPICETIFY_CONFIG/CustomApps`|

- `CustomApps`  folder in Spicetify executable directory.

If there are 2 apps having same name, app in Home directory is prioritized.

Two apps have been included to demonstrate how to create and inject an app:
- [Reddit](#reddit)
- [New Releases](#new-releases)
- [Lyrics Plus](#lyrics-plus)

### Reddit
Fetching top 100 Spotify posts in any subreddit. This app has native feels and behavior just like other Spotify apps: you can follow, save, play, open playlist/track/album directly. Moreover, it also can fetch Youtube posts and play them inside Spotify.  

![Reddit](https://i.imgur.com/OTrW2e8.png)

To install, run following commands:
```
spicetify config custom_apps reddit
spicetify apply
```

### New Releases
Aggregate all new releases from favorite artists, podcasts. Time range, release type, and other filters can be customized on the top right corner.

![New Releases](https://i.imgur.com/yDLxLv3.png)

To install, run following commands:
```
spicetify config custom_apps new-releases
spicetify apply
```

### Lyrics Plus
Get access to the current track's lyrics straight from the new Lyrics tab. Learn more [here](https://github.com/khanhas/spicetify-cli/tree/master/CustomApps/lyrics-plus).

![Lyrics Plus](https://i.imgur.com/XI9ZUPL.png)

To install, run following commands:
```
spicetify config custom_apps lyrics-plus
spicetify apply
```