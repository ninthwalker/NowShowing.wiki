## Installation for other Generic Docker servers

### Below is the syntax for starting the docker from command line.  
#### If you do not understand the docker commands below I would suggest for you to go learn more about docker first.
##### The commands below are for reference. Replace the contents with your own variables.
```
docker run -d \  
--name=nowshowing \  
--net=bridgde \  
-e TZ="America/Los_Angeles" \  
-e PLEX_SERVER_IP="192.168.1.55" \
-e PLEX_USERNAME="plexuser@gmail.com" \  
-e PLEX_PASSWORD="myPlexPassword" \  
-e SMTP_SERVER="smtp.gmail.com" \  
-e SMTP_PORT="587" \  
-e EMAIL_USERNAME="myemail@gmail.com" \  
-e EMAIL_PASSWORD="secretP@ssw0rd!" \  
-p 6878:6878/tcp \  
-v "/path/to/local/server/config/location":"/config":rw \  
ninthwalker/nowshowing  
```  
### Optional Variables:  
Use PLEX_TOKEN instead of PLEX_USERNAME and PLEX_PASSWORD  
`-e PLEX_TOKEN="hFHGh5G47KG32HGF"`  

Use PUID and GUID to change /config directory permissions  
`-e PUID="99"`  
`-e PGID="100"`  

You can now edit the `advanced.yaml` (and optionally `email_body.erb` & `web_email_body.erb`) with your own settings in your appdata dir. See `/config/advanced.yaml.example` or the Github Wiki for details.

By default, the email will be sent out every Friday at 10:30am, and the web report will be generated once a day at 11:30pm local time. To change the schedules, enter in your own cron time in the advanced.yaml file. Restart the docker to have the changes take effect. See this page for help creating a time/date in cron: https://crontab.guru/