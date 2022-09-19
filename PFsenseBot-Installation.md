**PFsenseBot Installation instructions** 
To deploy the PFsensebot (short: pfbot) we sugest using docker.

# preparation for DockerImage creation
You need to make a dir in your folder of choice (for example your home folder) 
```
mkdir pfsensebot
```
then place in the folder the [pfsenseBot.py](https://github.com/finos2/TR069-Bot/blob/main/PfsenseBot/pfsenseBot.py) file provided on the repo
and make a new text file named `Dockerfile` with the command 
```
nano Dockerfile
``` 
inside it , paste the following: 
```
FROM python:latest
WORKDIR /PfsenseBot
LABEL Maintainer="eimparas"
COPY pfbotV2.py /PfsenseBot
# Now the structure looks like this '/PfsenseBot/pfbotV2.py'
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get upgrade python3-pip -y
RUN pip3 install nextcord
RUN pip3 install pfsense-fauxapi
RUN pip3 install requests
CMD ["python3", "pfbotV2.py"]
```
save and exit, then 

# build your Docker Image with 
```
sudo docker build -t pfbot
```
# Bot config 
The bot's config file is stored outside the container , in a mounted folder. 
Create a folder someware in your system, and place in this folder the [config.py](https://github.com/finos2/TR069-Bot/blob/main/PfsenseBot/config.py) file , while making the apropriate changes. 
The `HOST`,`KEY`&`SECRET` Values refer to the connection to the pfsense FlauxAPI, its setup is covered [here](https://github.com/finos2/TR069-Bot/wiki/PFsense-FlauxAPI-Install-guide)

the `BOT_TOKEN`,`ADMIN_ID`&`CHANNEL_ID` refer to the connection to discord. 
* You get the Bot token when creating the Bot on discords developer portal , how to do this tis beyond the scope of the guide. 
* At the Discord "server" you depoly this bot , you will need to create a "allerts" channel, for the bot to send allerts to , this channel's ID you 
provide at `CHANNEL_ID`, 
* `ADMIN_ID` is the ID of the user that will get taged by the bot in case of CGNat or other malfunction of the network.


# Deploy the image , run the bot . 
My method of choice for runing/managing  docker containers is _compose_ , via portainer stacks . 
The following YAML compose is a example for how to run this bot , edit the nececery parameters like config mountpoint before deploying
```
---
version: "2.1"
services:
  pfbot:
    image:  pfbot:latest
    container_name: pfsensebot
    environment:
      - TZ=Europe/Athens
    volumes:
      - [ConfigMountPointOnHost]:/PfsenseBot/config
    restart: unless-stopped
```


