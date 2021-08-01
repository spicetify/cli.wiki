- [Windows](#windows)
    - [Powershell](#with-powershell-pre-built-binary)
    - [Scoop](#with-scoop)
    - [Chocolatey](#with-chocolatey)

- [MacOS](#macos)
    - [Shell (pre-built binary)](#with-shell-pre-built-binary)
    - [Homebrew/LinuxBrew](#with-homebrew-or-linuxBrew)
    - [AUR](#with-aur)
    - Trouble?
        - [Spotify from AUR](#spotify-installed-from-aur)
        - [Spotify from Snap](#spotify-installed-from-snap)
        - [Spotify from Flatpak](#spotify-installed-from-flatpak)

- [Linux - Legacy Spotify](#linux-legacy-spotify)

# Windows
## With Powershell (pre-built binary)
```powershell
Invoke-WebRequest -UseBasicParsing "https://raw.githubusercontent.com/khanhas/spicetify-cli/master/install.ps1" | Invoke-Expression
```
If you have problem with downloading, use this:
```powershell
Invoke-WebRequest -UseBasicParsing "https://raw.githubusercontent.com/khanhas/spicetify-cli/master/install_curl.ps1" | Invoke-Expression
```
## With Scoop
Follow this guide: https://github.com/TheRandomLabs/Scoop-Spotify

## With Chocolatey
Follow this guide: https://chocolatey.org/packages/spicetify-cli

# Linux and MacOS
## With shell (pre-built binary)
```bash
curl -fsSL https://raw.githubusercontent.com/khanhas/spicetify-cli/master/install.sh | sh
```

## With Homebrew or LinuxBrew
```bash
brew install khanhas/tap/spicetify-cli
```

## With AUR
```bash
yay -S spicetify-cli
```

### Note for Linux users
#### Spotify installed from AUR
Before applying Spicetify, you need to gain write permission on Spotify files, by running command:
```bash
sudo chmod a+wr /opt/spotify
sudo chmod a+wr /opt/spotify/Apps -R
```

**Note:** Your Spotify client location might be different.

#### Spotify installed from Snap 
Apps installed from Snap cannot be modified so you need to follow these steps to get Spicetify working:
1. Uninstall Spotify in Snap or run command `snap remove spotify`
3. Install Spotify using `apt`:
```sh
curl -sS https://download.spotify.com/debian/pubkey_0D811D58.gpg | sudo apt-key add - 
echo "deb http://repository.spotify.com stable non-free" | sudo tee /etc/apt/sources.list.d/spotify.list
sudo apt-get update && sudo apt-get install spotify-client
```
4. After Spotify is installed successfully, you need to gain read write permissions on Spotify files, by running commands:
```bash
sudo chmod a+wr /usr/share/spotify
sudo chmod a+wr /usr/share/spotify/Apps -R
```

**Note:** Your Spotify client location might be different.

#### Spotify installed from Flatpak
- You need to find where Flatpak stores your Spotify client. As in Manjaro, it stores mine in:
```
/var/lib/flatpak/app/com.spotify.Client/x86_64/stable/active/files/extra/share/spotify/
```
- Yours might be different, try these steps:
1. Find flatpak installation place with command: `flatpak --installations`
2. Go to that directory and dig in until you find folder which contain items like these:  

![flat2](https://user-images.githubusercontent.com/26436809/57563050-81408780-73dc-11e9-92e8-d0cc60502ff3.png)
  
After you have Spotify location, set `spotify_path` in config file to that directory:  
  
![flat2](https://user-images.githubusercontent.com/26436809/57563057-9ddcbf80-73dc-11e9-82d8-d31cdf7e9cef.png)
  
3. Find your `prefs` file:
It could be either in these two locations:
- `~/.config/spotify/prefs`
- `~/.var/app/com.spotify.Client/config/spotify/prefs`  

Check both, expand the right one to absolute path and set it to `prefs_path` in config file.

4. Finally in terminal, set read/write permission for it:
```bash
sudo chmod a+wr /var/lib/flatpak/app/com.spotify.Client/x86_64/stable/active/files/extra/share/spotify
sudo chmod a+wr -R /var/lib/flatpak/app/com.spotify.Client/x86_64/stable/active/files/extra/share/spotify/Apps
```

# Linux Legacy Spotify
If you wish to use old Spotify client v1.1.56 or older, you have to install spicetify v1.2.1. To install older release, please use install script to download pre-built package and specify version:

**Windows**: In powershell
```powershell
$v="1.2.1"; Invoke-WebRequest -UseBasicParsing "https://raw.githubusercontent.com/khanhas/spicetify-cli/master/install.ps1" | Invoke-Expression
```

**Linux/MacOS:** In bash
```bash
curl -fsSL https://raw.githubusercontent.com/khanhas/spicetify-cli/master/install.sh -o /tmp/install.sh
sh /tmp/install.sh 1.2.1
```

spicetify v1 code is available in branch [`legacy`](https://github.com/khanhas/spicetify-cli/tree/legacy) if you want to build from source.

If you want legacy themes, you can find them [here](https://github.com/morpheusthewhite/spicetify-themes/tree/legacy).
