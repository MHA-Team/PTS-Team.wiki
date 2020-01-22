In order to use MP4 automator, first install Sonarr and/or Radarr. Before activating the script, make any desired changes in /opt/appdata/sonarr|radarr/mp4_automator/autoProcess.ini. More info on the options [here](https://github.com/mdhiggins/sickbeard_mp4_automator/blob/master/README.md), please note that the API key section is not necessary in our case, only make the needed processing settings edits.

In order to activate the script, go to Settings >> Connect and create a new "Custom Script". Name it "postSonarr|Radarr.py" and point it at "/sickbeard_mp4_automator/postSonarr|Radarr.py". Enable "On Download" and "On UPTSrade" and disable "On Grab" and "On Rename", as shown in the attached picture.

![](https://pgblitz.com/media/sonarr-png.21/full)

It is highly recommended you first redeploy PTSClone if you deployed it before 2019-7-22
Once you redeployed PTSClone
run `nPTSexclude` add add your file pattern exclusions

You can uncomment the line `#*.mkv` to prevent mkv files from uploading. Changes to this file take effect on the next blitz/move cycle.