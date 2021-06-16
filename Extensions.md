Basically are Javascript files that will be evaluated along with Spotify main javascript.

Extension files can be store in:
- `Extensions`  folder in Home directory:  

|Platform|Path|
|-|-|
|**Windows**|`%userprofile%\.spicetify\Extensions\`|
|**Linux**|`~/.config/spicetify/Extensions`<br>or<br>`$XDG_CONFIG_HOME/spicetify/Extensions/`|  
|**MacOS**|`~/spicetify_data/Extensions`<br>or<br>`$SPICETIFY_CONFIG/Extensions`|

- `Extensions`  folder in Spicetify executable directory.

If there are 2 extensions having same name, extension in Home directory is prioritized.

Some Spotify API are exposed and put in global object `Spicetify`. Check out `global.d.ts` for API documentation.  

After put extension file into correct folder, run following command to install extension:
```bash
spicetify config extensions <file name>
spicetify apply
```
**Note:** Using `config` command to add extension always append file name to existed extensions list. It does not replace the whole key's value.

Or you can manually edit config file, add your desired extension filenames in `extensions` key, separated them by `|` character.  
Example:
```ini
[AdditionalOptions]
...
extensions = autoSkipExplicit.js|queueAll.js|djMode.js|shuffle+.js|trashbin.js
```
Then run:
```
spicetify apply
```

Below are list of default extensions that come with the distributed package:
- [Auto Skip Videos](#auto-skip-videos)
- [Bookmark](#bookmark)
- [Christian Spotify](#christian-spotify)
- [Full App Display](#full-app-display)
- [Keyboard Shortcut](#keyboard-shortcut)
- [Loopy Loop](#loopy-loop)
- [Pop-up Lyrics](#pop-up-lyrics)
- [Shuffle+](#shuffle)
- [Trash Bin](#trash-bin)
- [Web Now Playing](#web-now-playing)

### Auto Skip Videos 
**Filename:** `autoSkipVideo.js`  
Videos are unable to play in some regions because of Spotify's policy. Instead of jumping to next song in playlist, it just stops playing. And it's kinda annoying to open up the client to manually click next every times it happens. Use this extension to skip them automatically.

### Bookmark
**Filename:** `bookmark.js`  
Easily store and browse pages, play tracks or tracks in specific time. Useful for who wants to check out an artist, album later without following them or writing their name down.  
  
![Ext_bookmark](https://user-images.githubusercontent.com/26436809/86570213-e8db6e00-bfb2-11ea-9b22-f1bf67bdb862.png)

### Christian Spotify
**Filename:** `autoSkipExplicit.js`  
Auto skip explicit tracks

![Ext_ChristianDemo](https://i.imgur.com/yTUeWWn.png)

### Full App Display
**Filename:** `fullAppDisplay.js`  
Full App Display: Minimal album cover art display with beautiful blur effect background. Activating button locates in top bar. While in display mode, double click anywhere to exit. Right click anywhere to open setting menu.
  
![Ext_FAD](https://user-images.githubusercontent.com/26436809/86570950-12e16000-bfb4-11ea-936b-19a636908e54.png)

### Keyboard Shortcut
**Filename:** `keyboardShortcut.js`

Register some useful keybinds to support keyboard-driven navigation in Spotify client. Less time touching the mouse.
- <kbd>Ctrl</kbd> <kbd>Tab</kbd> / <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>Tab</kbd>: Navigate items in left sidebar menu.
- <kbd>Backspace</kbd>/<kbd>Shift</kbd> <kbd>Backspace</kbd>: Navigate history backward/forward.
- <kbd>PageUp</kbd>/<kbd>PageDown</kbd>: Force scroll up/down app page only (because mouse focus is sometimes in sidebar region and they scroll sidebar instead of app page).
- <kbd>J</kbd>/<kbd>K</kbd>: Scroll app page up/down. \*Tips hat to Vim users\*
- <kbd>Ctrl</kbd> <kbd>Q</kbd>: Open Queue page.
- <kbd>F</kbd>: Open up keyboard-driven navigation. Hit correct key sequences to open up place you want to go:

![KeyboardDemo](https://i.imgur.com/YX09Lc1.png)

### Loopy Loop
**Filename:** `loopyLoop.js`
Provide ability to mark start and end points on progress bar and automatically loop over that track portion.

![LoopyLoop](https://user-images.githubusercontent.com/26436809/106701099-d7823f00-6631-11eb-89bd-b4558ebdabd5.png)

### Pop-up Lyrics
**Filename:** `popuplyrics.js`
Have easy access to a pop-up window with the current song's lyrics.

![Pop-up Lyrics](https://i.imgur.com/bqo29H5.png)

### Shuffle+
**Filename:** `shuffle+.js`  
Detect current context (playlist, album, user collection or show), gather all its items and shuffle them with Fisher–Yates algorithm.
After injecting this extension, go to Queue and you can find 2 new buttons at page header:
    - Shuffle Context: detect current context and shuffle all its item.
    - Shuffle Queue: shuffle only 80 items or less that are visible in Queue page. It's only useful for mixed context queue.
For most of the time, just use Shuffle Context.

![Shuffle_1](https://i.imgur.com/Vy8fwMy.png)
![Shuffle_2](https://i.imgur.com/3CWieYj.png)

In right click menu of album/playlist/artist, there is option to play with Shuffle+ directly. You can also multiple select tracks and choose to play with Shuffle+:  

![Shuffle_3](https://i.imgur.com/eDPfeyh.png)
![Shuffle_4](https://i.imgur.com/EdFxkVv.png)
![Shuffle_5](https://i.imgur.com/2VwSHL2.png)

### Trash Bin
**Filename:** `trashbin.js`  
Throw songs/artists to trash bin and never hear them again (automatically skip). This extension will append a Throw to Trashbin option in tracks and artists link right click menu.

![Ext_Trash1](https://i.imgur.com/gnLOrbf.png)
![Ext_Trash2](https://i.imgur.com/lS6VySp.png)

### Web Now Playing
**Filename:** `webnowplaying.js`  


## Legacy Extensions

If you are running Spicetify 1.2.1 or below, and a supported Spotify version, you may also have access to the extensions listed below.

- [DJ Mode](#dj-mode)
- [New Release](#new-release)
- [Queue All](#queue-all)

### DJ Mode
**Filename:** `djMode.js`  
Easily setting up the client for your friends or audiences to choose, add song to queue but prevent them to control player. Plays button in album track list/playlist are re-purposed to add track to queue, instead of play track directly. Hide Controls option also allow you to hide all control button in player bar, Play/More/Follow buttons in cards.

![Ext_DJDemo](https://i.imgur.com/pOFEqtM.png)

### New Release
**Filename:** `newRelease.js`  
Aggregate all new releases from favorite artists, podcasts. Setting menu could be opened by right clicking at Bell icon.
  
![Ext_newrelease](https://user-images.githubusercontent.com/26436809/86569793-50dd8480-bfb2-11ea-8d82-be238d719660.png)

### Queue All
**Filename:** `queueAll.js`  
You like using Discover, New Releases page to find new music but adding each one of them to queue takes a lot of effort? If so, activate this  extensions and apply. At top of every carousel now has a "Queue All"  button to help you add all of them to queue. Note: Not available for playlist carousels. Just songs, albums ones.

![QueueAllDemo](https://i.imgur.com/D9ytt7K.png)