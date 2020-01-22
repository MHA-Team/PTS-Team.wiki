

<br>

<p align="center"><kbd><img src="https://PGBlitz.com//wikipics/PTSlady-night.gif" width="600""></kbd></p>

<br>

---------

_**Table of Contents**_
1. [Intro](#1-intro)
1. [The Domain Configuration Process](#2-The-Domain-Configuration-Process)
1. [CloudFlare settings](#3-CloudFlare-settings)
1. [PTS Deploy Traefik](#4-PTS-Deploy-Traefik)


---------


# 1. Intro

Freenom provides free domains so it is a good option to use!

---------

# 2. The Domain Configuration Process

Configuring a Freenom domain is straightforward. We are gonna use the built-in PTS Cloudflare option to deploy our freenom domain with traefik. 

---------

# 3. CloudFlare settings

Insert your freenom domain in CloudFlare. Change your domain nameservers to the ones given by CloudFlare. Go to Manage Domains on the FreeNom website, click on Manage FreeNom DNS and then change nameservers. We are done with FreeNom now. Wait for CloudFlare to pick up the changes and then we will continue configuring Cloudflare. Click the DNS tab. Add an A record with name portainer and insert your server ipv4 address (see below). Leave the orange cloud on and press add. Note: this process has to be done for every app. Eg. for Radarr insert name radarr and server ipv4 address. 

**NOTE: Portainer has to be added before deploying. Other apps do not need to be added before deploying. Could also be done afterwards.** 

<p align="center">
<img src="https://imgur.com/HquWRCc.png" width="600"/>
</p>

Now we have to configure some more settings or the orange cloud (DNS/CDN) is gonna cause issues. Putting it on gray makes your domain working, but exposes your server IP. Go to tab Crypto and change following options:

<p align="center">
<img src="https://i.imgur.com/iljH8oe.png" width="600"/>
</p>

And

<p align="center">
<img src="https://imgur.com/w0q4BzW.png" width="600"/>
</p>

---------

# 4. PTS Deploy Traefik

Open PTS and press 

1. Choose base app. 
1. Put your freenom domain. 
1. Insert email. 

Cloudflare settings: 

1. insert CLOUDFLARE ACCOUNT EMAIL. 
1. Insert GLOBAL api key. 
 *  Cloudflare > Overview tab > bottom right press get API key. 
1. Then deploy Traefik and you are good to go!



---------






