# radarrsyncarr
Syncs two Radarr instances through the web API.

This will allow you to maintain the same movies in your Radarr and Radarr4k Libraries.

# Installation
1. SSH into your server
1. sudo pts
1. Choose options 5
1. Choose option 2
1. type radarsyncarr
1. Hit Enter
1. type A to begin the installation

Once the install successfully completes, move on to the next heading.

## Gathering Your API Keys from Radarr
1. In your browser open radarr.yourdomain.com
1. Click on the Settings button
1. Click on General
1. Copy your API key
1. This key will be your RADARR_A_KEY

## Gathering Your API Keys from Radarr4k
1. In your browser open radarr4k.yourdomain.com
1. Click on the Settings button
1. Click on General
1. Copy your API key
1. This key will be your RADARR_B_KEY

Once you have both keys copied down to notepad, move on to the next heading.

## Gathering your RADARR_B_PROFILE_ID
1. Open radarr4k.yourdomain.com in your browser.
1. Press "F12"
1. Click on "Network" in the right-hand split of your screen
1. Scroll down and click "profile" it could be "qualityprofile" if using V3 as shown in 2nd image
1. click the down arrow to expand on the right-hand side under "preview"
![](https://github.com/syncarr/syncarr/raw/master/profile_id_example.png)
![](https://i.imgur.com/18M7ouT.png)

As you can see in the example directly above, my id would be 5

6. write down your id to be used in the next heading


# Configuring ENV Variables for radarrsyncarr in Portainer
1. In your browser open portainer.yourdomain.com
1. Click on Containers
1. Click on radarrsyncarr
1. Click on Duplicate/Edit
1. Click on Env under "Advanced container settings"
1. Where you see RADARR_A_KEY paste your Radarr API key into the value field
1. Where you see RADARR_B_KEY paste your Radarr4k API key into the value field
1. Where you see RADARR_B_PATH put the path to where your Radarr4k movies are stored i.e. /mnt/unionfs/4kmovies/ into the value field
1. Where you see RADARR_B_PROFILE_ID paste your RADARR_B_PROFILE_ID into the value field
1. Finally, click on the "Deploy the container" button

You will see 
Are you sure ?
A container with the same name already exists. Portainer can automatically remove it and re-create one. Do you want to replace it?

11. Click Replace

Congratulations you have deployed radarrsyncarr!!!

Original Project: https://github.com/syncarr/syncarr
