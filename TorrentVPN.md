
# Torrent VPN - _Still in Beta testing_

**DelugeVPN** and **rTorrentVPN** can be selected to be used with **PIA** (Private Internet Access) VPN.
###
***

Both sources are from [Binhex's Github](https://github.com/binhex/) where you can find more info about using a different VPN provider.


###
## **DelugeVPN**

To access **Deluge** either use http://delugevpn.(domain.com) or use port **_8112_** with (your-ip):8112 if accessing locally or SSH tunnelling.
* Please visit our [wiki](https://PTS/threads/reverse-proxy-basic-instructions.259/) page for more info on how to setup your subdomain

The default password is _**deluge**_
* We recommend changing it asap!
* You can do so by going to _Preferences_ and then _Interface_
<p align="center">
  <img src="https://raw.githubusercontent.com/Admin9705/PlexGuide.com-The-Awesome-Plex-Server/Version-5/scripts/torrentvpn/wiki-png/deluge-password.PNG" alt="deluge password"/>
</p>

You shouldn't need to change the default _**Downloads**_ locations but you can select them as I have
<p align="center">
  <img src="https://raw.githubusercontent.com/Admin9705/PlexGuide.com-The-Awesome-Plex-Server/Version-5/scripts/torrentvpn/wiki-png/deluge-downloads.PNG" alt="deluge downloads"/>
</p>

**Note from Binhex [DelugeVPN FAQ](https://lime-technology.com/forums/topic/44108-support-binhex-general/?tab=comments#comment-433613)**

**Q1.** How do I connect CouchPotato to DelugeVPN?

**A1.** To connect CouchPotato to DelugeVPN perform the following:-

**IMPORTANT** - If your connecting to DelugeVPN from a traditional (non dockerized) installation of CouchPotato then please ensure you have configured the LAN_NETWORK (see FAQ "I'm struggling to configure LAN_NETWORK correctly, can you give some examples?" for help) environment variable for DelugeVPN (you can left click and "Edit" the configuration if you've already created the container).

1. Start DelugeVPN and login to the webui, then enable Preferences->Daemon->Allow Remote Connections
2. Restart DelugeVPN Docker container
3. Open Deluge authorisation file /config/auth and note the username and password, it should be in the format:-

`<admin username>:<admin password>:<level>`

The default value is as follows:-

`admin:deluge:10`

If the above doesn't exist then please add to the auth file and restart the container before continuing.

4. Go to the CouchPotato webui->Settings>Downloaders>Deluge
5. Configure Host as <host ip address>:58846
6. Configure the Username and Password as specified in the auth file
7. Click on Test Deluge button, if it all works then you should see success.

###
## **rTorrentVPN**

To access **rTorrent** either use https://rtorrentvpn.(domain.com) or port **_3000_** with (your-ip):3000 if accessing locally or SSH tunnelling.
* Please visit our [wiki](https://PTS/threads/reverse-proxy-basic-instructions.259/) page for more info on how to setup your subdomain
* _This version of **rTorrentVPN** is using the Flood interface_

When first using **rTorrentVPN** you will be greeted with a login page
* Input anything you want to use

<p align="center">
  <img src="https://raw.githubusercontent.com/Admin9705/PlexGuide.com-The-Awesome-Plex-Server/Version-5/scripts/torrentvpn/wiki-png/rtorrentvpn11.PNG" alt="rTorrentVPN Login"/>
</p>


You will then see a page with a list of setup processes that should all have green ticks next to them
* If after a while nothing has changed then just refresh the page
* You will need to input the login info you chose before to continue

<p align="center">
  <img src="https://raw.githubusercontent.com/Admin9705/PlexGuide.com-The-Awesome-Plex-Server/Version-5/scripts/torrentvpn/wiki-png/rtorrentvpn22.PNG" alt="rTorrentVPN Ticks"/>
</p>

Now you should see the Flood main interface page to begin using

<p align="center">
  <img src="https://raw.githubusercontent.com/Admin9705/PlexGuide.com-The-Awesome-Plex-Server/Version-5/scripts/torrentvpn/wiki-png/rtorrentvpn33.PNG" alt="rTorrentVPN Actually"/>
</p>

**Note from Binhex [rTorrentVPN FAQ](https://lime-technology.com/forums/topic/44108-support-binhex-general/?tab=comments#comment-433613)**

**Q1.** Why are some of my settings reverting when I restart rutorrent?

**A1.** So rutorrent is purely a web frontend to rtorrent, and as such does NOT modify any settings for rtorrent, the only settings you can save using rutorrent are settings for rutorrent itself, i.e. things like enabling/disabling plugins, settings for plugins etc.

If you want to modify things like incoming port, enabling/disabling dht, and folders for incomplete/complete downloads then you will have to modify the rtorrent config file, this is located in /config/rtorrent/config/rtorrent.rc please make sure you use something like notepad++ (not windows notepad) to prevent the line endings being modified.

***

###
## **TESTING VPN TUNNEL WORKS**

**Q2.** How can I verify that the Torrent client is using the VPN tunnel?

**A2.** You can verify this by loading a custom torrent that returns the IP address that is used to connect to the tracker, instructions on how to do this shown below:-

1. Go to website [Check My Torrent IP Address](http://torguard.net/checkmytorrentipaddress.php)

2. Click on the "Check my torrent IP" button to download the torrent

3. Open Deluge webui and add the torrent

4. Highlight the added torrent and go to the "Status" tab at the bottom left of the screen

5. The "Tracker Status" should return something like this:-

`checkmytorrentip.net: Error: Success, Your torrent client IP is: 10.156.1.1`

6. If the tunnel is correctly established then IP address should be different to the IP address from your ISP.
***

**Another way to check if your IP is being leaked is to use [I Know What You Download](http://iknowwhatyoudownload.com)**

***

Still trying to get it to work flawlessly with **PTS** but do not have enough knowledge to figure it out, so if anyone can see where I'm going wrong, please let us know or better yet, send a **Pull request** with your solution.
