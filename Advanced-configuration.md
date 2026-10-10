Here are some features for advanced users.

# URL Configuration
It is possible to force set some confguration flags of YTPlayer via the page URL.

Current options include:
- `ytpl_theme`: Force sets the theme of the application. Options are `dark` and `light`.
- `ytpl_looping`: Force sets whether the player loops after finishing a playlist or not. Options are `on` and `off`.
- `ytpl_shuffle`: Force sets whether the player shuffles playlists. Options are `on` and `off`.
- `ytpl_playlist`: Force sets the playlist that the player starts on. This accepts any valid playlist ID (a number for default playlists, `c` and a number for custom playlists). For example, `c0`.

Options are separated by a semicolon (`;`) and are inserted after a hash (`#`).

An example of a url: `https://iwltechnology.github.io/ytplayer/#ytpl_theme:light;ytpl_looping:on;ytpl_shuffle:on;ytpl_playlist:c0`

These URLs can be generated automatially by simply right-clicking a playlist on the home page and selecting `Generate a quick link`.

# Experimental features

## Always play
This is a hidden, experimental feature, identifier `localData.settings.alwaysPlay`. 

It enables automatic restarting of YouTube videos after you have gone offline and back online again, and force-plays or force-pauses the video on state change, meaning that you can only pause or play videos by using the controls bar.

To enable it persistently, open your browser console on YTPlayer and run `localData.settings.alwaysPlay = "true"`.

This feature persists across backups and currently has no exposed UI interface.