.

<p align="center">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki" target="_blank"><img src="https://pgblitz.com/media/4-wiki-png.189/full" width="200"/>
  <a href="https://PTS/" target="_blank"><img src="https://pgblitz.com/media/5-plexguide-png.188/full" width="200"/>
  <a href="https://PTS/threads/plexguide-install-instructions.243/" target="_blank"><img src="https://pgblitz.com/media/1-install-png.191/full" width="200"/>
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/PTS-Intro-&-Quick-FAQ-101" target="_blank"><img src="https://pgblitz.com/media/6-new-png.187/full" width="200"/>
  <a href="https://PTS/threads/your-discord-invite.769/" target="_blank"><img src="https://pgblitz.com/media/3-discord-png.190/full" width="200"/>
  <a href="https://PTS/dbtech-donate/monthly-developer-costs.1/donate" target="_blank"><img src="https://pgblitz.com/media/2-donation-png.192/full" width="200"/>
</p>

----
**WARNING! This has nothing to do with SuperTransfer2**

# Table of Contents: RClone (Cache)

* [Official Logo](https://github.com/MHA-Team/PTS-Team/wiki/RClone-Cache#official-logo)
* [About RClone](https://github.com/MHA-Team/PTS-Team/wiki/RClone-Cache#about-rclone)
* [Installing Unencrypted Cache via PlexGuide](https://github.com/MHA-Team/PTS-Team/wiki/RClone-Cache#installing-rclone-unencrypted-cache-via-PTS)
* [Installing Encrypted Cache via PlexGuide - Still in testing!!!](https://github.com/MHA-Team/PTS-Team/wiki/RClone-Cache#installing-rclone-encrypted-cache-via-PTS)
* [PTS Forum Support](https://github.com/MHA-Team/PTS-Team/wiki/RClone-Cache#PTS-forum-support-rclone)


## Official Logo

<p align="center"><kbd><img src="https://pgblitz.com/media/snip20180505_233-png.119/full"></kbd></p>

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/RClone-Cache#table-of-contents-rclone-cache" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## About RClone

Is a "rsync for cloud storage" - Google Drive, Amazon Drive, S3, Dropbox, Backblaze B2, One Drive, Swift, Hubic, Cloudfiles, Google Cloud Storage, Yandex Files

* Website: https://rclone.org/
* Project GITHUB: https://github.com/ncw/rclone
* Contributors: https://github.com/ncw/rclone/graphs/contributors
* Donate: https://rclone.org/donate/

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/RClone-Cache#table-of-contents-rclone-cache" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Installing RClone Unencrypted Cache via PTS

### Launch PlexGuide

Select the following options once PTS is loaded: PTS Program Suite > Beta > RClone (Unencyrpted)


----

## Configure RClone (Cache)

When you deploy the unencrypted portion of the program for the FIRST TIME, you should see RClone complaining about a file missing.  Basically, you are creating a file for the first time.  You may be asking if you catch on; why unionFS? Well, it was part of the prior setup we had, but it allows us to move data across on our terms, with better control. This also prevents endless amounts of data building up in the cache; where as everything that is ready to be transfered is sitting in /mnt/move... thus meaning while your waiting; your able to watch your media!

-----

**[Part 1 of 2 - Setting up Google Drive]**

<kbd>
  <img src="https://pgblitz.com/media/snip20180415_289-png.10/full">
</kbd>


_Demo Picture: New RClone Start Configuration_

* Type the Letter "**n**" to create a NEW Remote for RClone.

----

<kbd>
  <img src="https://pgblitz.com/media/snip20180415_290-png.11/full">
</kbd>


_Next, call the remote "**gdrive**" <<< case sensitive_

* Drive Type: Select Option #**11** for Google Drive (Version RClone 1.40)
* Google Client ID: LEAVE BLANK and Press ENTER
* Google Client Secret: LEAVE BLANK and Press ENTER

----

<kbd>
  <img src="https://pgblitz.com/media/snip20180415_291-png.12/full">
</kbd>

* **Drive Scope:** Select Option Number **1** (From the Picture Above)
* **Root Folder ID:** Just Press [ENTER]
* **Service Account File:** Just Press [ENTER]
* Asks you About Config?
  * **y** - only if you are physically on the machine (rarer these days)
    * Login with the CORRECT Google Account and Copy the Code
  * **n** - if using remotely, somewhere else (most cases these days)
    * Copy the http:// link & Paste it into your Browser
* Login with the CORRECT Google Account and Copy the Code.
* Paste the Code into Terminal and Press Enter
* **n** - for 'Configure this as a team drive?'
* **y** - Yes this is OK
* DO NOT QUIT - Continue

**[Part 2 of 2 - Setting up Cache]**

1. Setup a New Remote

<p align="center"><img src="https://pgblitz.com/media/snip20180505_239-png.120/full"></p>

2. Name it ```cache``` - This is case senstive!

3. Press 6 for Cache (make sure to check, the numbers can change)

<p align="center"><img src="https://pgblitz.com/media/snip20180505_240-png.121/full"></p>

4. Type ```gdrive:``` - This is case senstive!

<p align="center"><img src="https://pgblitz.com/media/snip20180505_241-png.122/full"></p>

5. Leave the URL Blank

<p align="center"><img src="https://pgblitz.com/media/snip20180505_242-png.123/full"></p>

6. Type in your PLEX User Name (Recommend to keep it case sensitive)

<p align="center"><img src="https://pgblitz.com/media/snip20180505_243-png.124/full"></p>

7. Type in your PLEX Password

<p align="center"><img src="https://pgblitz.com/media/snip20180505_244-png.125/full"></p>

8. Chunk Size: ```10MB``` - You can type exactly

<p align="center"><img src="https://pgblitz.com/media/snip20180505_245-png.126/full"></p>

9. Info Age: ```6h``` - You can type exactly

<p align="center"><img src="https://pgblitz.com/media/snip20180505_247-png.127/full"></p>

10. Chunk Total Size: ```10G``` - You can type exactly

<p align="center"><img src="https://pgblitz.com/media/snip20180505_249-png.128/full"></p>

11. Check your config, type ```y``` and press ENTER to SAVE! Then press ```q``` and then ENTER to exit!

12. To check on everything, type:

* ```ls -la /mnt/gdrive```
* ```ls -la /mnt/unionfs```

They should mirror each other (it's recommend to drop some kind of file in Google to verify that it's correct)

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/RClone-Cache#table-of-contents-rclone-cache" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>
-----

## Installing RClone Encrypted Cache via PTS

NOTE: Still in testing - Do Not Use!!!!

### Launch PlexGuide

Select the following options once PTS is loaded: PTS Program Suite > Beta > RClone (Encyrpted)

----

## Configure RClone (Cache Encryption)

When you deploy the encrypted portion of the program for the FIRST TIME, you should see RClone complaining about a file missing.  Basically, you are creating a file for the first time.  You may be asking if you catch on; why unionFS? Well, it was part of the prior setup we had, but it allows us to move data across on our terms, with better control. This also prevents endless amounts of data building up in the cache; where as everything that is ready to be transfered is sitting in /mnt/move... thus meaning while your waiting; your able to watch your media!

-----

**[Part 1 of 4 - Setting up Google Drive]**

<kbd>
  <img src="https://pgblitz.com/media/snip20180415_289-png.10/full">
</kbd>


_Demo Picture: New RClone Start Configuration_

* Type the Letter "**n**" to create a NEW Remote for RClone.

----

<kbd>
  <img src="https://pgblitz.com/media/snip20180415_290-png.11/full">
</kbd>


_Next, call the remote "**gdrive**" <<< case sensitive_

* Drive Type: Select Option #**11** for Google Drive (Version RClone 1.40)
* Google Client ID: LEAVE BLANK and Press ENTER
* Google Client Secret: LEAVE BLANK and Press ENTER

----

<kbd>
  <img src="https://pgblitz.com/media/snip20180415_291-png.12/full">
</kbd>

* **Drive Scope:** Select Option Number **1** (From the Picture Above)
* **Root Folder ID:** Just Press [ENTER]
* **Service Account File:** Just Press [ENTER]
* Asks you About Config?
  * **y** - only if you are physically on the machine (rarer these days)
    * Login with the CORRECT Google Account and Copy the Code
  * **n** - if using remotely, somewhere else (most cases these days)
    * Copy the http:// link & Paste it into your Browser
* Login with the CORRECT Google Account and Copy the Code.
* Paste the Code into Terminal and Press Enter
* **n** - for 'Configure this as a team drive?'
* **y** - Yes this is OK
* DO NOT QUIT - Continue

**[Part 2 of 4 - Setting up Cache]**

1. Setup a New Remote

<p align="center"><img src="https://pgblitz.com/media/cache-jpg.149/full"></p>

2. Name it ```cache``` - This is case senstive!

3. Press 6 for Cache (make sure to check, the numbers can change)

<p align="center"><img src="https://pgblitz.com/media/cache0-jpg.150/full"></p>

4. Type ```gdrive:/encrypt``` - This is case senstive!

<p align="center"><img src="https://pgblitz.com/media/cache1-jpg.151/full"></p>

5. Leave the URL Blank

6. Type in your PLEX User Name (Recommend to keep it case sensitive)

<p align="center"><img src="https://pgblitz.com/media/cache2-jpg.152/full"></p>

7. Type in your PLEX Password

<p align="center"><img src="https://pgblitz.com/media/cache3-jpg.153/full"></p>

8. Chunk Size: ```10MB``` - You can type exactly

<p align="center"><img src="https://pgblitz.com/media/cache4-jpg.154//full"></p>

9. Info Age: ```6h``` - You can type exactly

<p align="center"><img src="https://pgblitz.com/media/cache5-jpg.155/full"></p>

10. Chunk Total Size: ```10G``` - You can type exactly

<p align="center"><img src="https://pgblitz.com/media/cache6-jpg.156/full"></p>

11. Check your config, type ```y``` and press ENTER to SAVE!

<p align="center"><img src="https://pgblitz.com/media/cache7-jpg.157/full"></p>

12. DO NOT QUIT - Continue

**[Part 3 of 4 - Setting up Encryption side of cache]**

This encrypted mount will be for unionfs.service.

* **n** < For New remote
* **cachecrypt** < for the name
* **8** < For Encrypt/Decrypt (double check the number select incase)
* **cache:** (this will already point to the encrypted folder within your gdrive)
* **2** < Encrypt standard
* **1** < Turn on Directory Encryption
* **y** < type your own password (make up a secure one and write it down somewhere safe otherwise use the one from before if you already created it for whichever original encrypted folder you want to use - for example _**DTHBCH434G45**_)
* **y** < type your own salt password (make up a different secure one and write it down somewhere safe otherwise use the one from before if you already created it for whichever original encrypted folder you want to use - for example _**ER7UNK7UB6C44**_)

Should see something like this:

[![N|Demo](https://pgblitz.com/media/cachecrypt-jpg.158/full)]

**[Part 4 of 4 - Setting up Encryption for move script]**

This encrypted mount will be used for the move.sh to upload stuff to your Google Drive.

* **n** < For New remote
* **gcrypt** < for the name
* **8** < For Encrypt/Decrypt (double check the number select in case)
* **gdrive:/encrypt** (encrypt being the name of the rclone encrypted folder within your gdrive)
* **2** < Encrypt standard
* **1** < Turn on Directory Encryption
* **Y** < type your own password (use the same password as above for crypt - for example _**DTHBCH434G45**_)
* **Y** < type your own salt password (use the same SALT password as above for crypt - for example _**ER7UNK7UB6C44**_)

Should see something like this:

[![N|Demo](https://pgblitz.com/media/gcrypt-jpg.159/full)]

* Then press ```q``` and then ENTER to exit!

To check on everything, type:

* ```ls -la /mnt/gdrive```
* ```ls -la /mnt/unionfs```

They should mirror each other (it's recommended to drop some kind of file in Google to verify that it's correct)

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/RClone-Cache#table-of-contents-rclone-cache" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

----

## PTS Forum Support: RClone

https://PTS/forums/PTS-3rd-party-programs.148/

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/RClone-Cache#table-of-contents-rclone-cache" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

----

[![N|Demo](https://pgblitz.com/media/PTSdemo-png.16/full)](https://PTS)

[![N|Solid](https://camo.githubusercontent.com/348b82630f4f5be3c775c9caed3bb5765b0b3018/687474703a2f2f692e696d6775722e636f6d2f785370773438322e706e67)](https://PTS/forums/PTS-scripting.94/) [![N|Solid](https://camo.githubusercontent.com/653f9f8e115242dddb8f6282d17c8ef550844294/687474703a2f2f692e696d6775722e636f6d2f6d464f304f75582e706e67)](https://PTS/forums/development.14/)

-----

IGNORE ALL THIS (Notes)

**DEVELOPMENT:** RClone Cache is being implemented for PlexGuide, but is not fully ready.

RClone Cache basically is ... (will continue to be improved upon).

**RClone Beta Install:**  Before you proceed onward an as a warning for now, install RClone Beta before proceeding onward for testing with

`curl https://rclone.org/install.sh | sudo bash -s beta`

Below are two major ways you can utilized RClone Cache for PlexGuide:

* [RClone Cache Unencrypted](https://github.com/MHA-Team/PTS-Team/wiki/RClone-Cache#rclone-cache-unencrypted)
* [RClone Cache Encrypted](https://github.com/MHA-Team/PTS-Team/wiki/RClone-Cache#rclone-cache-encrypted)

## RClone Cache Unencrypted

In rclone config, make a Google Drive mount (type **11** as of RClone 1.40). Name it "**gdrive**". Select type **1**, "**Drive**" Put in your API and Secret from [console.developers.google.com](console.developers.google.com). Note that this can be from a different account than your unlimited. Say _**no**_ to the token question, then copy paste this into your web browser. Sign in to the account with unlimited GD storage, then copy the confirmation code it gives you back into RClone. Finally, confirm the mount.

Next, make a Cache mount (type **6** as of RClone 1.40) and name it "**cache**". It is currently unknown what settings are ideal for PTS users. Point it at **gdrive:** (or whatever your PTS folder in GD is) and put in your Plex credentials if auto-sync is desired. All reading traffic (Sonarr, Radarr, Plex, etc) should be passed through this mount, whereas uploading traffic (Move script) should point at the direct mount.

## RClone Cache Encrypted

In rclone config, make a Google Drive mount (type **11** as of RClone 1.40). Name it "**gdrive**". Select type **1**, "**Drive**" Put in your API and Secret from console.developers.google.com. Note that this can be from a different account than your unlimited. Say _**no**_ to the token question, then copy paste this into your web browser. Sign in to the account with unlimited GD storage, then copy the confirmation code it gives you back into RClone. Finally, confirm the mount.

Next, make a Cache mount (type **6** as of RClone 1.40) and name it "**cache**". It is currently unknown what settings are ideal for PTS users. Point it at **gdrive:/encrypt** (or whatever your PTS folder in GD is) and put in your Plex credentials if auto-sync is desired.

Next, make a Crypt mount (type **8** as of RClone 1.40) and name it "**crypt**" and point it at "**cache:**:". This will be the output directory that will be read by Plex. Secure it with a Password and Salt. All reading traffic (UnionFS, Plex, Sonarr, Radarr) should read from here as to avoid API bans.

Finally, make another Crypt mount and name it "**gcrypt**". Point this at "**gdrive:/encrypt**" directly. This should be used by the Move script and all other write-traffic.

**_Use or [RClone](https://github.com/MHA-Team/PTS-Team/wiki/RClone-&-UnionFS) guide if you need more info._**

_Visit our Website By Click the Picture Below!_
[![N|Demo](https://pgblitz.com/media/PTSdemo-png.16/full)](https://PTS)

[![N|Solid](https://camo.githubusercontent.com/348b82630f4f5be3c775c9caed3bb5765b0b3018/687474703a2f2f692e696d6775722e636f6d2f785370773438322e706e67)](https://PTS/forums/PTS-scripting.94/) [![N|Solid](https://camo.githubusercontent.com/653f9f8e115242dddb8f6282d17c8ef550844294/687474703a2f2f692e696d6775722e636f6d2f6d464f304f75582e706e67)](https://PTS/forums/development.14/)
