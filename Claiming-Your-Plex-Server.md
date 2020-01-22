

----

# Claim your Plex Server

NOTE: This is for the Portainer Method

1. Head over to your Portainer service at http://ipv4:9000/

<p align="center">
  <img src="https://i.imgur.com/oiBegmm.png" alt="PlexGuide.com Logo"/>
</p>

2. Open the Plex container and press Duplicate/Edit

<p align="center">
  <img src="https://i.imgur.com/M380uWB.png" alt="PlexGuide.com Logo"/>
</p>

3. Browse to the bottom and press Env

<p align="center">
  <img src="https://i.imgur.com/7E55IJf.png" alt="PlexGuide.com Logo"/>
</p>

4. Press add environment variable

<p align="center">
  <img src="https://i.imgur.com/yOwugiC.png" alt="PlexGuide.com Logo"/>
</p>

5. In a new tab, go here and login using the details of the Plex Account that will own the server: https://plex.tv/claim

<p align="center">
  <img src="https://i.imgur.com/8YCJUoCg.png" alt="PlexGuide.com Logo"/>
</p>

6. Press Copy to Clipboard button. If you don't, the code will not be copied properly! Also, notice the code is valid only for 4 minutes!

Head back to Portainer and do the following:
In "Name" write "PLEX_CLAIM" and in "Value" you can paste the code you copied earlier.
Notice that you need to paste the whole thing, including the "claim-" part!

7. Press Deploy Container and wait until the container is Healthy. You can press Replace, don't worry...

<p align="center">
  <img src="https://i.imgur.com/b58LOvc.png" alt="PlexGuide.com Logo"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/jTzw4AY.png" alt="PlexGuide.com Logo"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/jIqbjJl.png" alt="PlexGuide.com Logo"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/lxQzS50.png" alt="PlexGuide.com Logo"/>
</p>

8. After the container is healthy, head over to https://app.plex.tv/ and login with the same account as the one for the Plex Token! Then you should see your server under the server list!


