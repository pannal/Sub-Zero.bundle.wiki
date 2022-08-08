## Normal installation

#### If you still have access to the Plugin Directory/Repository in Plex Web, look [here](https://support.plex.tv/hc/en-us/articles/201053758)

#### Otherwise
* Grab the [latest release](https://github.com/pannal/Sub-Zero.bundle/releases/latest)
* unpack it
* place the `Sub-Zero.bundle` folder inside `~/Library/Application Support/Plex Media Server/Plug-ins/` (Windows: `%LOCALAPPDATA%\Plex Media Server\Plug-ins`) (Ubuntu: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins)
* restart your Plex Media Server.

Afterwards it should be automatically updated.

Additionally, you need to enable the plugin for the library:
- go to Settings -> Server -> Agents -> Movies/TV Shows.
- select the metadata provider you use on your library, e.g.: Freebase (movies) or TheTVDB (series) - Please Note: Any of the newer agents will _not_ work (instead use the older agents "TheTVDB" and "Plex Movie (legacy)"!)
- enable Sub-Zero Subtitles (TV/Movies)
- configure them.
- refresh your library (or individual movies/TV shows)

## Development/Testing Installation

To install a development version, see [[Developers-Corner|Developers-Corner]]

[[Next page|Configuration]]

[[Back to main page|Home]]