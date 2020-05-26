## Write permission
To let `spicetify` modify app assets, you need to gain permission on Spotify files:
```bash
sudo chmod a+wr /var/lib/flatpak/app/com.spotify.Client/current/active/files/extra/share/spotify
sudo chmod a+wr /var/lib/flatpak/app/com.spotify.Client/current/active/files/extra/share/spotify/Apps -R
```

## Using Custom Apps and node_modules
`spicetify` uses symlink to support Custom Apps and `node_modules` features so they could be available in browser file system.
Because of `flatpak` isolating nature, you need to override its permission to let Spotify have access to those symlink locations. Run these commands in terminal:
```bash
spicetify_path=$(dirname $(spicetify -c))
sudo flatpak override --filesystem="$spicetify_path/CustomApps/" com.spotify.Client
sudo flatpak override --filesystem="$spicetify_path/Extensions/" com.spotify.Client
```
These commands will add user's `CustomApps` and `Extensions` folders to flatpak file system. There is another `CustomApps` folder locating in `spicetify` executable directory. If you can find it, use the same command above to override it too.

All set, your Spotify is good to go!