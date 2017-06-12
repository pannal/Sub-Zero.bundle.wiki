#TODO: Fix this page with new pics

<a name="top"></a>
# Accessing the configuration

To access the configuration of Sub-Zero, first select the Channels menu, and then press the little cogs icon.
You can also access Sub-Zero's settings from the Agents menu in your PMS configuration.

![Channels](https://github.com/pannal/Sub-Zero.bundle/blob/master/Wiki/ImagesV2/Channel/Select_Channels.png)
![Select Gear Icon](https://github.com/pannal/Sub-Zero.bundle/blob/master/Wiki/ImagesV2/Channel/Select_Gear_Icon.png)

The configuration page will now show. Let's go through that for a short couple of steps:

## Language configuration
![Language](https://github.com/pannal/Sub-Zero.bundle/blob/master/Wiki/ImagesV2/Conf/Conf_Languages.png)

1. Subtitle language (1)/(2)/(3): The languages to download subtitles for
2. Additional Subtitle languages (Use [ISO-639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) or [IETF](http://data.okfn.org/data/core/language-codes#resource-ietf-language-tags) language codes, on a comma separated list)
3. Only download foreign/forced subtitles
4. Treat [IETF language](https://en.wikipedia.org/wiki/IETF_language_tag) tags as [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) (e.g. pt-BR = pt; this means that a pt-BR language tag will display as "Portuguese" in clients)
5. Restrict to one language (Only used if you only download for one language, and will avoid MyMedia.**LangCode**.srt)
6. When detecting embedded subtitles in a media, and it's without a language code (UND/Unknown), it will be treated as selected language number 1

<a name="Provider"></a>
## Provider configuration
Sub-Zero allows you to select the best subtitle from multiple providers
To configure those, look 

### [[here|Provider]]


<a name="Scanning"></a>
## Scanning configuration
![Scanning](https://github.com/pannal/Sub-Zero.bundle/blob/master/Wiki/ImagesV2/Conf/Conf_Scanning.png)

1. I keep the exact (release-) filename of my media files: 
   * If you don't rename your media files automatically or manually and keep the original release's file names, enabling this option may help finding suitable subtitles for your media. Otherwise: disable this.
2. Scan: Include embedded subtitles: 
   * When enabled, subliminal finds embedded subtitles (ignoring forced) that are already present within the media file.
3. Scan: Include external subtitles: 
   * When enabled, subliminal finds subtitles located near the media file (or in the configured sub-folder) on the filesystem. (SideCars)
4. Scan: include "exotic" embedded or external subtitle formats (anything else than .srt/.ssa/.ass)
   * Enabling this if you got subtitles in other formats than above, but do note, that they most likely req. transcoding
5. Scan: Which external subtitles should be picked up
   * Exact: Only is media file and subtitles are named identical
   * Loose: Filename contains the media filename
   * Any: Pickup any file

<a name="Scores"></a>
## Scores configuration
![Scores](https://github.com/pannal/Sub-Zero.bundle/blob/master/Wiki/ImagesV2/Conf/Conf_Scores.png)

1. Minimum score for TV-Show subtitle download (keep the default value for best results)
   * When configured, what is the minimum score for subtitles to download them? Lower scored subtitles are not downloaded. See [here](https://github.com/pannal/Sub-Zero.bundle/wiki/Media-Score) for more info
2. Minimum score for Movie download (keep the default value for best results)
   * When configured, what is the minimum score for subtitles to download them? Lower scored subtitles are not downloaded.See [here](https://github.com/pannal/Sub-Zero.bundle/wiki/Media-Score) for more info

<a name="HI"></a>
## Hearing Impeared configuration
![HI](https://github.com/pannal/Sub-Zero.bundle/blob/master/Wiki/ImagesV2/Conf/Conf_HI.png)

1. Download hearing impaired subtitles:
   * "prefer": score subtitles for hearing impaired higher
   * "don't prefer": score subtitles for hearing impaired lower
   * "force HI": skip subtitles if the hearing impaired flag isn't set
   * "force non-HI": skip subtitles if the hearing impaired flag is set
2. Remove Hearing Impaired tags from downloaded subtitles

<a name="PostManipulate"></a>
## Post Manipulation
![Post Manipulation](https://github.com/pannal/Sub-Zero.bundle/blob/master/Wiki/ImagesV2/Conf/Conf_After_Manipulation.png)

1. Fix common whitespace/punctuation issues in subtitles
2. Fix common OCR errors in downloaded subtitles
3. Change colors of subtitles

<a name="store"></a>
## Subtitles storage configuration
![Storage](https://github.com/pannal/Sub-Zero.bundle/blob/master/Wiki/ImagesV2/Conf/Conf_Storage.png)

1. Store subtitles next to media files (instead of metadata)
   * (default: current media file's folder) See [[Store as metadata or on filesystem|Store-as-metadata-or-on-filesystem]]
2. Subtitle format to convert and save as
3. Subtitle folder: 
   * See [[Store as metadata or on filesystem|Store-as-metadata-or-on-filesystem]]
4. Custom Subtitle folder
   * See [[Store as metadata or on filesystem|Store-as-metadata-or-on-filesystem]]
5. Fall back to metadata storage if filesystem storage failed
   * If PMS is running on Linux, or on Windows as a service, it has to have read/write rights to media storage, in order to be able to scan/save subtitle files next to the media. If that fails, we can instead store in the PMS Library
6. When saving a subtitle file next to a media, set file permissions as configured
7. When scanning a filestore, if we find subtitles for a media file that is non-existant, SZ will delete it
8. On media playback: search for missing subtitles (refresh item)

<a name="scheduler"></a>
## Scheduler configuration
![Scheduler](https://github.com/pannal/Sub-Zero.bundle/blob/master/Wiki/ImagesV2/Conf/Conf_Schedule.png)

1. Scheduler: Periodically search for recent items with missing subtitles
   * Here you can specify a scheduled interval, where SZ can catch up on missing subs
2. Scheduler: Recent items to consider per library 
   * The "Search for missing subtitles"-task only considers those items in the recently-added list, that are at most this old
3. Scheduler: Recent items to consider per library
   * Limit the above search per library
4. Scheduler: Periodically search for better subtitles
5. Scheduler: Days to search for better subtitles (max: 30 days)
6. Scheduler: Overwrite manually selected subtitles when better found
7. Scheduler: Overwrite subtitles with non-default subtitle modifications when better found
   * If you made a special modification to a subtitle, then override regardless, if a better one is found

<a name="develop"></a>
<a name="advanced"></a>
## Advanced configuration
![Advanced1](https://github.com/pannal/Sub-Zero.bundle/blob/master/Wiki/ImagesV2/Conf/Conf_Adv1.png)

1. Amount of data to store for the history
2. How many download tries per subtitle (on timeout or error): How often should we retry a failed subtitle download?
3. Ignore folders (...)
   * If a folder contains one of the files named `subzero.ignore`, `.subzero.ignore`, `.nosz`, don't process them. This applies to sections/libraries, movies, series, seasons, episodes
4. Ignore anything in the following paths (comma-separated)
<a name="EnableChannel"></a>
5. Enable Sub-Zero channel.this will disable manual operation, but still allows Sub-Zero to work automatically
6. Access PIN (any amount of numbers, 0-9)
   * Allows you to restrict access to SZ menu or configuration
   * SZ needs to be restarted for this to take affect. See [[Adv. Channel menu|Advanced-usage#advanced]] item 2
7. Access PIN valid for minutes
   * How many minutes above PIN is valid in a session

![Advanced2](https://github.com/pannal/Sub-Zero.bundle/blob/master/Wiki/ImagesV2/Conf/Conf_Adv2.png)

1. Call this executable upon successful subtitle download
   * Here you can specify a file to be executed after SZ finish downloading a subtitle
   * Available parameters: `%(subtitle_language)s %(subtitle_path)s %(subtitle_filename)s %(provider)s %(score)s %(storage)s %(series_id)s %(series)s %(title)s %(section)s %(filename)s %(path)s %(folder)s %(season_id)s %(type)s %(id)s %(season)s`
2. Check for correct folder permissions of every library on plugin start
   * if enabled, SZ checks for write permissions of your library folders and warns about them in the plugin channel
<a name="loglevel"></a>
3. How verbose should the logging be?: 
   * Controls how much info SZ writes into the log files (default: only warnings) - this is decoupled from your PMS 
4. Log subtitle modification (debug)
<a name="console-logging"></a>
5. Log to console (for development/debugging): 
   * You know when you need it
6. Help the developers collecting anonymous usage statistics
   * Helps in planning new features

[[Next page|User-Guide]]

[[Back to main page|Home]]

[Go to top](#top)