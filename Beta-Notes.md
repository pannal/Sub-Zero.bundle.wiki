# Glossary
- PMS: Plex Media Server
- SZ: Sub-Zero
- beta branch: develop-2.1

# How do I get Beta 2.1?

## Without Git (harder for you because you'll need to do the following every time you want to update)
- Follow the manual installation routine from [here](Developers-Corner#manualdevelopmenttesting-installation)
- While doing that, don't download a release, but download [the develop-2.1 branch](https://github.com/pannal/Sub-Zero.bundle/archive/develop-2.1.zip) instead
- no need to edit `Contents/Info.plist`


## With Git
- install git for your platform and make sure you can run `git --help` inside the command line of your choice
- `git clone https://github.com/pannal/Sub-Zero.bundle.git` into your PMS plugins folder
- `git checkout develop-2.1`
- done

Once you've done that, you can simply use `git pull` to receive updates from the beta branch, then restart your PMS or go to the SZ advanced menu and restart the plugin.