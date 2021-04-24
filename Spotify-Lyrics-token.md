This section is for retrieving a valid token for extension [](Popup Lyrics). Spotify only provides lyrics officially for a few countries, if your account is not registered at those countries, lyrics functionality in Spotify app will never be available for you. So, the workaround is using a VPN service to change your IP address to one of countries that Spotify lyrics is available (e.g. Japan, Vietnam, Thailand,...).

1. After connected to VPN, open your browser in Incognito mode, navigate to Spotify website and register a new account.
2. Navigate to https://open.spotify.com and login. Play a few songs to confirm that lyrics functionality is available for your new account (Microphone icon should appear on player bar).
3. Hit <kbd>Ctrl + Shift + i</kbd> to open up web developer tools, switch to Network tab to sniff Spotify API requests.
4. Hit <kbd>Ctrl + R</kbd> while you are in Network tab. You can see bunch of requests flooding in:

![sply1](https://i.imgur.com/GFmKLmW.png)

5. Click on any `GET` request on domain `gae-spclient.spotify.com` and you can see request detail on the right panel. On right panel, scroll all the way down and focus on `authorization` field:

![sply2](https://i.imgur.com/bFOoPlh.png)

6. Copy the string that starts with "Bearer ...", open Popup Lyrics settings menu and paste it in input field under Spotify section:

![sply3](https://i.imgur.com/cxMQlzr.png)

7. **[IMPORTANT] Log out your new Spotify account or close Incognito browser immediately after that**. And try your best not to log in that account ever again. It is because Spotify will generate new token every time you log in, so you have to do the whole request sniffing all over again.

