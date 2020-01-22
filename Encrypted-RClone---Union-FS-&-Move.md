.

<p align="center">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki" target="_blank"><img src="https://pgblitz.com/media/4-wiki-png.189/full" width="200"/>
  <a href="https://PTS/" target="_blank"><img src="https://pgblitz.com/media/5-plexguide-png.188/full" width="200"/> 
  <a href="https://PTS/threads/plexguide-install-instructions.243/" target="_blank"><img src="https://pgblitz.com/media/1-install-png.191/full" width="200"/> 
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/PTS-Intro-&-Quick-FAQ-101" target="_blank"><img src="https://pgblitz.com/media/6-new-png.187/full" width="200"/> 
  <a href="https://PTS/threads/your-discord-invite.769/" target="_blank"><img src="https://pgblitz.com/media/3-discord-png.190/full" width="200"/> 
  <a href="https://PTS/dbtech-donate/monthly-developer-costs.1/donate" target="_blank"><img src="https://pgblitz.com/media/2-donation-png.192/full" width="200"/> 
</p>

----

#### (Maintained By - Deiteq)

![N](https://camo.githubusercontent.com/f77b6479ad8f227f62675fe0c761e4eb207c561d/68747470733a2f2f72636c6f6e652e6f72672f696d672f72636c6f6e652d313230783132302e706e67)

## Configure RClone config as Root

Note: This bit can be ignored if using plexguide install
```sh
sudo su
rclone config
```

## Configuring RClone
May change due to version | Currently for version 1.38

_**Part 1 of 3**_

- **N** < For New remote
- `gdrive` < for the name
- **9** < For Google Drive (double check the number select incase)
- Enter Your Google ID
- Enter Your Google Secret
- **N** < for headless machine #### NOTE: if you're on a VM or the actual machine with an interface (GUI), select **Y**.  
- Enter Your Verification Code
- [Json Question] If you see this, leave it blank and press enter!
- **N** < Configure this as a team drive?
- **Y** < If asking all is ok?

_**Part 2 of 3**_

- This encrypted mount will be used for the `move-en.sh` to upload stuff to your Google Drive
- **N** < For New remote
- `gcrypt` < for the name
- **7** < For Encrypt/Decrypt (double check the number select in case)
- `gdrive:/encrypt` (encrypt being the name of the rclone encrypted folder within your gdrive)
- **2** < Encrypt standard
- **Y** < type your own password (make up a secure one and write it down somewhere safe otherwise use the one from before if you already created it for whichever original encrypted folder you want to use)
- **Y** < type your own salt password (make up a different secure one and write it down somewhere safe otherwise use the one from before if you already created it for whichever original encrypted folder you want to use)
- Should see something like this:

```sh
[gcrypt]
remote = gdrive:/encrypt
filename_encryption = standard
password = *** ENCRYPTED ***
password2 = *** ENCRYPTED ***
```

- **Y** < If asking all is ok?


_**Part 3 of 3**_

- This encrypted mount will be for `unionfs-encrypt.service` to avoid bans as it will use plexdrive4
- **N** < For New remote
- `crypt` < for the name
- **7** < For Encrypt/Decrypt (double check the number select incase)
- `/mnt/plexdrive4/encrypt` (encrypt being the name of the rclone encrypted folder within your gdrive)
- **2** < Encrypt standard
- **Y** < type your own password (use the same password as above for gcrypt)
- **Y** < type your own salt password (use the same **SALT** password as above for gcrypt)
- Should see something like this:

```sh
[crypt]
remote = /mnt/plexdrive4/encrypt
filename_encryption = standard
password = *** ENCRYPTED ***
password2 = *** ENCRYPTED ***
```

- **Y** < If asking all is ok?
- **Q** < to quit

*********** It is recommended that you restart after this


***

For those that are curious:-
* `/mnt/gdrive` = Direct link to your Google Drive
* `/mnt/.gcrypt` = Direct link to your **_Encrypted_** folder on Google Drive
* `/mnt/plexdrive4` = Mount to your Google Drive but with Plexdrive to avoid bans (for use by apps like **Plex** ) - _This is Read-Only_
* `/mnt/encrypt` = The _**Encrypted**_ mount with Plexdrive (`/mnt/plexdrive4/encrypt`) - _This is Read-Only_
* `/mnt/move` = This is the folder that will get it's contents uploaded to your Google Drive (apps like **Sonarr** & **Radarr** will place their completed files here)
* `/mnt/unionfs` = This is a combination of `/mnt/move `& `/mnt/plexdrive4 `or `/mnt/encrypt `(most apps like **Plex** should point to this location)
