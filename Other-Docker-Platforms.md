## Installation for other Generic Docker servers

### Below are the various ways to run NowShowing v2 using docker:  
##### If you do not understand the docker commands, I would suggest for you to learn a little about docker first. The commands below are for reference. Replace the contents with your own variables.  <br> 

#### **Option 1) docker run** command-line with all variables specified at run time:  
```
docker run -d \  
--name=nowshowing \  
--net=bridgde \  
-e TZ="America/Los_Angeles" \    
-p 6878:6878/tcp \  
-v "/path/to/local/server/config/location":"/config":rw \  
ninthwalker/nowshowing:v2  
```  

#### **Option 2) docker-compose** using a docker-compose.yml file that looks something like this:
```
nowshowing:
 image: ninthwalker/nowshowing:v2
 container_name: nowshowing
 volumes:
  - /opt/nowshowing:/config
 ports:
  - 6878:6789
 environment:
  - TZ=America/Los_Angeles
 restart: always
```
Then run: `docker-compose up -d`  

#### **Option 3) docker run** command-line with variables specified in .env file that looks like this:
```
TZ=America/Los_Angeles
```
Then run: 
```
docker run -d \    
--name=nowshowing \    
--net=bridgde \  
--env-file=nowshowing.env \  
ninthwalker/nowshowing:v2  
```
<br>

### Optional Variables:   
`PUID="99"`  
`PGID="100"`

Use PUID and GUID to change /config directory permissions  
`PUID="99"`  
`PGID="100"` 

You can now edit the `advanced.yaml` (and optionally `email_body.erb` & `web_email_body.erb`) with your own settings in your appdata dir. See `/config/advanced.yaml.example` or the Github Wiki for details.

By default, the email will be sent out every Friday at 10:30am, and the web report will be generated once a day at 11:30pm local time. To change the schedules, enter in your own cron time in the advanced.yaml file. Restart the docker to have the changes take effect. See this page for help creating a time/date in cron: https://crontab.guru/