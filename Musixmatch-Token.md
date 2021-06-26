This section is for retrieving a valid token to use in extensions [Popup Lyrics](https://github.com/khanhas/spicetify-cli/wiki/Extensions#pop-up-lyrics) and custom app [Lyrics Plus](https://github.com/khanhas/spicetify-cli/wiki/Custom-Apps#lyrics-plus). Only requirement is that you need to install Musixmatch official app, which is also web based app as Spotify.

1. **Linux:** https://download-app.musixmatch.com/download  
**Windows:** install it via Windows Store.

2. **You don't have to log in!**

3. Now in Musixmatch app, hit `Ctrl + Shift + i` to bring up DevTools.

![mxm1](https://i.imgur.com/jMGMgCc.png)

4. Switch to Network tab. Hit `Ctrl + R`. Filter results with "apic":

![mxm2](https://i.imgur.com/QdwqtQa.png)

5. Click at any result, it will show up request detail panel. Scroll all the way down. Note down `usertoken`

![mxm3](https://i.imgur.com/ZsGwKG3.png)

For example request above, I should note down:
```
200501593b603a3fdc5c9b4a696389f6589dd988e5a1cf02dfdce1
```

6. Open Popup Lyrics setting menu, paste your personal token in input field under Musixmatch section and turn the switch on.

![mxm4](https://i.imgur.com/yvrkllb.png)
