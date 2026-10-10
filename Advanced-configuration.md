# Here are some features for advanced users.

## URL Configuration
It is possible to force set some confguration flags of YTPlayer via the page URL.

Current options include:
- <code>ytpl_theme</code>: Force sets the theme of the application. Options are <code>dark</code> and <code>light</code>.
- <code>ytpl_looping</code>: Force sets whether the player loops after finishing a playlist or not. Options are <code>on</code> and <code>off</code>.
- <code>ytpl_shuffle</code>: Force sets whether the player shuffles playlists. Options are <code>on</code> and <code>off</code>.
- <code>ytpl_playlist</code>: Force sets the playlist that the player starts on. This accepts any valid playlist ID (a number for default playlists, <code>c</code> and a number for custom playlists). For example, <code>c0</code>.

Options are separated by a semicolon (<code>;</code>) and are inserted after a hash (<code>#</code>).

An example of a url:

    https://iwltechnology.github.io/ytplayer/#ytpl_theme:light;ytpl_looping:on;ytpl_shuffle:on;ytpl_playlist:c0

These URLs can be generated automatially by simply right-clicking a playlist on the home page and selecting <code>Generate a quick link</code>.

## Experimental features

### Always play
This is a hidden, experimental feature, identifier <code>localData.settings.alwaysPlay</code>. 

It enables automatic restarting of YouTube videos after you have gone offline and back online again, and force-plays or force-pauses the video on state change, meaning that you can only pause or play videos by using the controls bar.

To enable it persistently, open your browser console on YTPlayer and run <code>localData.settings.alwaysPlay = "true"</code>.

This feature persists across backups and currently has no exposed UI interface.