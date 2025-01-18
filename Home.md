This project is meant to be a helper app for Apple Music.

The main planned feature, the one it's named after, are Synclists (short for 'Synchronizable Smart Playlists'). 

Apple Music's official Smart Playlist implementation doesn't allow them to be synced to the user's Cloud library if the playlist has any rules dependant on other playlists. This is an extremely limiting restriction, as most useful usages of Smart Playlists rely on mapping songs from other playlists. Smart playlists also can't be created on mobile versions of Apple Music, therefore, they're not avaiable on mobile devices at all.

AM-Synclists fixes this by using Smart Playlist-like rules but mapping them to normal, non-smart playlists. This way, they can be synced seemlessly to the user's Cloud Library.

***

### Limitations
- Because it relies on Apple Music's API, the app requries an interent connection to do its thing. It also will not work with songs that aren't synced to the Cloud Library;
- Not as many optios for rules as Smart Playlists;

### Improvements (compared to Smart Playlists)
- Allows for playlists mapping songs from the whole of Apple Music's catalog, not just the user's library;
- Synclists can be synced to the Cloud Library, and thus accross devices;
- Available on mobile;
