### Simple answer: SZ matches filenames and PMS metadata against subtitle info. Keeping the format (HDTV, WEB-DL, BluRay, etc.) is most important for correct matching.

#### Keeping the release group (if any) helps finding perfect matches, as well

A score of a subtitle is determined by the matching components of the media metadata (from the filename and the PMS) against the available subtitle info (depends on the provider). If your minimum movie score setting in SZ is too high and the info contained in the filename or metadata amounts to less than the score, the subtitles found on any provider won't match.

Since version 2.0 matching doesn't only rely on the filename that much, but also fills missing info from the PMS metadata. **Keep in mind that if you rename your media files, please keep the format information (like HDTV, WEB-DL, BluRay, etc.).**

This is the basis of the score determination for a subtitle of a [movie](https://github.com/pannal/Sub-Zero.bundle/blob/master/Contents/Libraries/Shared/subliminal/video.py#L202), and this for an [episode](https://github.com/pannal/Sub-Zero.bundle/blob/master/Contents/Libraries/Shared/subliminal/video.py#L141).

The more matching data between a filename/PMS metadata and a subtitle, the higher the subtitle score, and the higher the likeliness, that a subtitle is "good" for your file.

You can see how matching is done by setting [SZ's `log_level` setting to `DEBUG`](Sub‐Zero-Configuration#loglevel) and studying the log files.

**In short: renaming a media file while dropping info about its content (codecs, formats, language, year ...) will lower the quality of subtitles you get, or even stop you from getting any subtitles at all, depending on your minimum score for episodes or movie subtitles. You can rename the files to your liking, though. "Guessit", which is used by SZ for detecting info from the filename, is pretty smart.**

[Original Forum Post](https://forums.plex.tv/discussion/comment/1234850/#Comment_1234850)

[[Back to main page|Home]]