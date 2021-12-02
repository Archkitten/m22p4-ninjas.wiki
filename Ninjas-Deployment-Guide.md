# Ninjas Deployment Guide

Site is located at [76.88.115.31:5000](http://76.88.115.31:5000). I'll eventually get it to work with https...\
I'll add service file and nginx soon, it's already done for [CSA](https://github.com/Archkitten/m22p1-weenies/wiki/Weenies-Deployment-Guide).\
Freenom.com doesn't let me create an account and also says everything is unavailable so ¯\\_(ツ)\_/¯

## Q&A

**Did you deploy last Trimester?**\
Yes.\
\
**Any success stories?**\
Yes, fixed an issue with gunicorn/homesite.\
\
**Do you understand need for deployment?**\
Deployment allows others to access our project from across the web without needing to build it themselves.\
\
**What do you need to get started? AWS or RPi?**\
RPi 3\
I should use RPi 4, but RPi 3 works and I'm too stubborn to change it now\
\
**How frequently do you plan to update your deployment?**\
I plan to update the project at the end of every week, this way it avoids updating into something broken or unfinished.\
\
**Do you plan to deploy from multiple branches or forks?**\
I plan to, but it's something I'll need to learn how to do.

## Initial Setup

### Resources Needed
* Raspberry Pi 3 or higher
* HTMI Cable
* External Monitor
* Keyboard and Mouse
* Ethernet Cable or WiFi USB

### Step 1: Raspberry Pi Necessary Packages
`sudo apt install python3-pip nginx`\
`sudo pip3 install virtualenv`\
`sudo apt-get install libatlas-base-dev` <-- Fixed an issue with gunicorn/homesite

### Step 2: Import Project from GitHub
`cd dev`\
`git clone (repository link)`\
Repository Link is gotten from **GitHub Main Page > Code > HTTPS > Copy to clipboard**\
Example: `git clone https://github.com/Archkitten/m22p4-ninjas.git`

### Step 3: Virtual Enviornment
`cd (repository name)`\
`virtualenv -p /usr/bin/python3 (homesite name, probably your repository name)`\
`source (homesite name)/bin/activate`\
`pip install gunicorn`\
`pip install -r requirements.txt`\
Running project manually, for testing purposes: `(homesite name)/bin/gunicorn --bind 0.0.0.0:5000 main:app`\
`deactivate`\

### Step 4: Creating a service file for the project
**This is like making a script that runs the project for you, instead of manually running it each time.**\
`cd /etc/systemd/system`\
`sudo nano (service name, probably your repository name).service`\
Type or copy-paste into (service name).service:
```
[Unit]
Description=Gunicorn instance to serve homesite web project
After=network.target

[Service]
User=(system administrator)
Group=www-data
WorkingDirectory=(file path of repository)
Environment="PATH=(file path of repository)/homesite/bin"
ExecStart=(file path of repository)/homesite/bin/gunicorn --workers 3 --bind unix:homesite.sock -m 007 main:app

[Install]
WantedBy=multi-user.target
```
Example of (system administrator): `pi`\
Example of (file path of repository): `/home/pi/dev/m22p4-ninjas`

### Step 5: Enable service file
**systemctl enable will allow the service file to run upon startup, in case the Raspberry Pi ever goes down.**\
`sudo systemctl start (service name)`\
Checking to see if your service succeeded: `systemctl status (service name)`\
If service failed: `systemctl daemon-reload` `sudo systemctl stop (service name)` Then fix the error and try again.\
`sudo systemctl enable (service name)`

### Step 6: Nginx, Optional
**Normally your service file uses tomcat to startup, but Nginx is more stable so...**\
`cd /etc/nginx/sites-available`\
`sudo nano (nginx file, probably same as homesite name)`\
Type or copy-paste into (nginx file):
```
server {
    listen 80;
    listen [::]:80;
    server_name idea.(repository name).com;

    location / {
        include proxy_params;
        proxy_pass http://unix:/(file path of repository)/(homesite name).sock;
    }
}
```
Example of (repository name): `ninjas`\
Check to make sure file has no errors:\
`sudo ln -s /etc/nginx/sites-available/(homesite name) /etc/nginx/sites-enabled`\
`sudo nginx -t`\
If there are no errors, restart Nginx:\
`sudo systemctl restart nginx`

### Step 7: Port Forwarding
**The process is different for everyone depending on router type.**
1. Enter Router IP address in search bar, then log in
1. Go to port forwarding section
1. Map to port 5000

### Step 8: VNC, Optional
**This has nothing to do with the project, but will allow you to remotely connect to your Raspberry Pi without needing an external monitor and keyboard in the future.**
1. Start VNC Server on your Raspberry Pi
1. Install VNC Viewer on whatever device you wish
1. Create a VNC account, connect by using the account credentials of the Raspberry Pi

## Updating Project

### Script:
```
#!/bin/bash
cd ~/dev/(repository name)
git pull
source (homesite name)/bin/activate
pip install -r requirements.txt
(homesite name)/bin/gunicorn --bind 0.0.0.0:5000 main:app
```
Make script executable:\
`sudo chmod +x (script filename).sh`