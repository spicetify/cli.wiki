### 1. Cannot find `pref_file`
- **Windows**: 
    1. There is great chance that you are using Windows Store Spotify. Please double check that in Spotify About page.
    2. If you are actually using Windows Store Spotify, remove it completely. Go to Spotify website to download normal version installer.

- **Linux**
    1. In `bash`, run `cd ~` and `find | grep "spotify/prefs$"`
    2. If it returns a path to prefs file, copy its absolute path to `prefs_path` field in `config.ini`.

### 2. Spotify got an update. I ran `spicetify apply` or `spicetify update`, now my Spotify is totally messed up.
Reinstall Spotify and run `spicetify backup apply`.
After any Spotify update, always run `spicetify backup apply`.  
Optionally, make Spotify shortcut to run `spicetify auto` (instead of direct path to spotify executable), so that Spicetify can backup and apply, when it needs to, then launch Spotify automatically.