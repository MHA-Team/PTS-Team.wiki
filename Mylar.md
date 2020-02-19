![](https://github.com/evilhero/mylar/blob/master/data/images/mylarlogo.png)

_**Table of Contents**_

1. [Intro](#1-intro)
2. [Application Access](#2-application-access)
3. [Configuration Information](#3-configuration-information)
4. [Summary](#4-summary)
----
# 1. Intro

Mylar is an automated Comic Book downloader (cbr/cbz) for use with SABnzbd, NZBGet and torrents. Also provides an OPDS server distribution.

# 2. Application Access

Protocol | Address | Notes
--- | --- | ---
traefik** | mylar:8090 | Only for [[Internal App-to-App Communication]]
https | mylar.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:8090 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:8090 | Ideal Only for Local Servers

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!

# 3. Configuration Information
## Settings
### Web Interface
1. Enable some authentication if desired. Add a username and password and set your preferred login method.
1. Make sure `Launch Browser on startup` is disabled.
1. You'll need a [ComicVine API](https://comicvine.gamespot.com/api/) Key for Mylar to be useful. [Create an account](https://comicvine.gamespot.com/login-signup/), and your key will be at [the top of this page](https://comicvine.gamespot.com/api/).
1. Set the Comic Location path to `/mnt/unionfs/comics`
   1. `This needs confirmation`
1. _Optional_: Check Enforce Permissions.
   1. Directory CHMOD = 777
   1. File CHMOD = 660
   1. Owner = 1000
   1. Group = 1000
1. _Optional_: Enable Series-Annual Integration.
1. Save and then restart the app.

> If you enable OPDS server, DO NOT ENABLE `OPDS Fetch MetaInfo`. It queries the file system.
### Download settings
(These instructions are for NZBGet. Adapt for other Download Apps)
#### Configure NZBGet
1. Log into https://nzbget._yourdomain_.com
1. Go to Settings > Categories
1. Scroll to bottom, click `Add Another Category`
1. Name it `mylar`
#### Configure Mylar
1. Set Usenet client to NZBGet
1. Fill in the server stuff like it would be in sonarr / radarr / etc
1. Set values:
   1. Host: `nzbget`
   1. Port: `6789`
   1. Username:  Your NZBGet Username
   1. Password:  Your NZBGet Password
   1. Category: `mylar`
   1. Use SSL: `No`
   1. NZBGet Download Directory: Leave Blank
   1. Enable Completed Download Handling: `X`
### Search Providers
1. Click Add Indexer (`+`).

1. Select "Newznab".
1. Add the following:
   1. Use Newznab: `X`
   1. NewzNab Name: NZBHydra
   1. NewzNab Host: `http://nzbhydra:5076`
   1. Verify SSL: Disabled
   1. API Key: Your NZBHydra2 API Key
   1. Enabled: `X`

### Quality and Post Processing
1. Enable Failed Download Handling: `X`
1. Enable Automatic-Retry for Failed Downloads: `X`
1. Enable Post-Processing: `X`
1. When Post-Processing `move` the files

### Advanced Settings
> These settings are up to the user
1. Rename Files: `X`
1. Folder Format: `$Series ($Year)`
1. File Format: `$Series $Annual $Issue ($Year)`

# 4. Summary

