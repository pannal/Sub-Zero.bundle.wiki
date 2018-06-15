<a name="Q1"></a>
### Q1: Sub-Zero is not visible among the channels
Most likely, channel mode has been disabled. See [[EnableChannel|Sub‐Zero Configuration#advanced-configuration]]
If so, go to `Settings/Agents` of your server, and select the `Movies/Plex Movie` tab. In there, you'll find an entry for Sub-Zero, and can press the gear icon to launch the settings of it

<a name="Q2"></a>
### Q2: I'm running the plugin for the first time and want to have subtitles for all of my old items

In your library sidebar press the three dots and select "Refresh All Metadata" ([more info](https://support.plex.tv/articles/200289306-scanning-vs-refreshing-a-library/)). This will re-download the library's metadata (e.g. posters, descriptions, subtitles, and other info) from the internet. Note that large libraries might run into API usage limits imposed by the various subtitle provider websites, you will just need to be patient and run the refresh multiple times over a couple of days. 

![Finding Refresh All Button](https://support.plex.tv/wp-content/uploads/sites/4/2013/09/mceclip2-19.png)

<a name="Q3"></a>
### Q3: Sub-Zero complains about permissions
Your library folders should be writable by the user your Plex server runs as.
  * make sure your PMS system user owns your example library folder `/path/to/library` or
  * make sure your PMS system user shares a common group with your downloaders that manage your library folders, and the libraries are chmod 775

If running [QuickBox](https://quickbox.io/), then:
* In a terminal, type: `apt-get install acl`
* Then [Follow](https://quickbox.io/ufaqs/plex-cannot-readwrite-my-media-directory/) 

<a name="Q4"></a>
### Q4: After I install Sub-Zero it finds some but not all subtitles for my media

[[You might be hitting rate-limits if you search a large library|User-Guide#attention-on-the-initial-refresh]]

<a name="Q5"></a>
### Q5: Sub-Zero Reports "Please enable me; currently I do nothing"

Locate your [Plex Meta-Data Agents](https://support.plex.tv/hc/en-us/articles/200241558-Agents) settings, and you will see a new source available for Sub-Zero. As of writing, this Sub-Zero meta-data source is found on libraries of type "Movies" or "Shows". See [[this page|Agent-configuration]] for more info

<a name="Q6"></a>
### Q6: Sub-Zero doesn't find any or wrong subtitles for my media

Although SZ tries to be smart, folder/file-naming may be your issue. See [[How Matching Works|How-Matching-Works]] for more info. If you use software to rename your media files, be sure to read up on [[Refiners|Refiners]].

Also you may want to [[adjust the scoring system|Media-Score]].

<a name="Q7"></a>
### Q7: Where are the logs

See [[Logs|Logs]]

<a name="Q8"></a>
### Q8: What is the "I keep the exact release title" setting?

It's a special case for OpenSubtitles. They support matching for an exact filename (they call it tag match). When the option is turned on, SZ also tries the exact match (in addition to a hash based match), and if found, scores it the same as an exact hash match.<br><br>
Turning this on should not have a big negative effect if you have some renamed files.<br><br>
But consider this: You've got release name `Blabla.2015.x264-GROUP.mkv` and you rename it to `Blabla.mkv`. SZ searches for that filename on OpenSubtitles and some other dude (there are many of them) have added it as an alternative filename for his/her subtitle - you'll most likely get that subtitle because it's being treated with the highest possible score.
But as the tag match is treated the same as a hash match, the sanity checks are applied as well, which may help enough to not get any wrong subtitles.<br><br>
Due to the nature of OpenSubtitles one can add `Moviename Blabla Subtitle HEHEHE` as a subtitle name and specify multiple movie hashes, and alternative file names (tags), which may match your local file. The feature was added because Sub-Zero can't determine enough info from `Moviename Blabla Subtitle HEHEHE` because the uploader was lazy, but it may find the full filename in the alternative names list.

<a name="Q9"></a>
### Q9: DistributionNotFound Error

Your PythonPath may include your system python.<br>
Please [follow this to fix the issue](https://forums.plex.tv/discussion/209304/suggestion-debian-packages-and-pythonpath).

<a name="Q10"></a>
### Q10: Addic7ed only returns subtitles for a single language
Be sure to set your [Addic7ed account's language settings](http://www.addic7ed.com/panel_edit_profile.php) to `all`.

<a name="Q10"></a>
### Q10: The Background task for recently added missing subtitles doesn't work/find anything
Before that task does anything, SZ needs to "know" about your items by creating an empty subtitle storage information for them. In order for this to happen, [please refresh your library metadata once](#Q2).

<a name="Q11"></a>
### Q11: I've changed the primary metadata agent for my library and now my old movies don't get any subtitles
Changing the primary metadata provider for your library doesn't change the provider used when an item was added to the library. Either enable SZ for the old primary metadata agent as well, or break down the library and re-create it.


[[Back to main page|Home]]