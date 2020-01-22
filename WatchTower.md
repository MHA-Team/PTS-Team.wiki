_**Table of Contents**_

1. [Intro](#1-Intro)
2. [Setting up watchtower](#2-Setting-up-watchtower)
3. [Summary](#3-Summary)

----
# 1. Intro

[Watchtower](https://github.com/containrrr/watchtower) is a program that monitors all the deployed Docker containers and automatically updates the containers when there's a new version of the image available, by performing a restart of the container. It ensures your images are kept up-to-date.

# 2. Setting up watchtower
SSH into your machine, Type the following to access your PTS Menu Interface: `sudo pts` 
<br />
Select  ` [10] Settings ` as follows:
<p align="center">
<a href="#"><img src="https://github.com/Goatoverlordwastaken/PGwikiassets/blob/master/PTS_MENU_SELECT_SETTINGS.png" width="600"/>
</p>
Select `[4] WatchTower :  Auto-Update Application Manager`:
<p align="center">
<a href="#"><img src="https://github.com/Goatoverlordwastaken/PGwikiassets/blob/master/PTS_SELECT_WT.png" width="600"/>
</p>
This puts us in the main interface for the watchtower.
<p align="center">
<a href="#"><img src="https://github.com/Goatoverlordwastaken/PGwikiassets/blob/master/WT.png" width="600"/>
</p>
The options are pretty self explanatory here,

`[1] Containers: Auto-Update All` - Regularly updates all your container to latest available images.
<br/>`[2] Containers: Auto-Update All Except | Plex & Emby` - Regularly updates all your container to latest available images, except Plex & Emby
<br/>`[3] Containers: Never Update` - Never update your container to latest available images, unless you do it manually.

`[Z] - Exit` - return to previous menu.

# 3. Summary

PTS enables you to utilize watchtower in a few simple ways. If you wish to learn more, visit their GitHub @ [https://github.com/containrrr/watchtower](https://github.com/containrrr/watchtower)

