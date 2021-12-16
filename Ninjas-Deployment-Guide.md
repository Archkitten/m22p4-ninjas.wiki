# Ninjas Deployment Guide

Site is located at [www.crahpi.tk](https://crahpi.tk).\
¯\\_(ツ)\_/¯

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
I plan to update the project every Thursday at 7:00 PM.\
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
`deactivate`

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
Environment="PATH=(file path of repository)/(homesite name)/bin"
ExecStart=(file path of repository)/(homesite name)/bin/gunicorn --workers 3 --bind unix:(homesite name).sock -m 007 main:app

[Install]
WantedBy=multi-user.target
```
Example of (system administrator): `pi`\
Example of (file path of repository): `/home/pi/dev/m22p4-ninjas`\
Example of (homesite name): `compapter`

### Step 5: Enable service file
**systemctl enable will allow the service file to run upon startup, in case the Raspberry Pi ever goes down.**\
`sudo systemctl start (service name)`\
Checking to see if your service succeeded: `systemctl status (service name)`\
If service failed: `systemctl daemon-reload` `sudo systemctl stop (service name)` Then fix the error and try again.\
`sudo systemctl enable (service name)`

### Step 6: Nginx
**Normally your service file uses tomcat to startup, but Nginx is more stable so...**\
`cd /etc/nginx/sites-available`\
`sudo nano (nginx file, probably same as homesite name)`\
Type or copy-paste into (nginx file):
```
server {
    listen 80;
    listen [::]:80;
    server_name (domain name) (public ip address);

    location / {
        include proxy_params;
        proxy_pass http://unix:/(file path of repository)/(homesite name).sock;
    }
}
```
Example of (domain name): `crahpi.tk`\
Example of (public ip address): `76.88.115.31`\
Example of (file path of repository): `/home/pi/dev/m22p4-ninjas`\
Example of (homesite name): `compapter`\
Check to make sure file has no errors:\
`sudo ln -s /etc/nginx/sites-available/(homesite name) /etc/nginx/sites-enabled`\
`sudo nginx -t`\
If there are no errors, restart Nginx:\
`sudo systemctl restart nginx`

### Step 7: Port Forwarding
**The process is different for everyone depending on router type.**
1. Enter Router IP address in search bar, then log in
1. Go to port forwarding section
1. Allow ports 80 and 443. This will allow nginx and ssl (https).

### Step 8: Certbot
Install Snapd, similar to apt:\
`sudo apt install snapd`\
`sudo reboot`\
`sudo snap install core; sudo snap refresh core`\
Install Certbot using Snapd:\
`sudo snap install --classic certbot`\
`sudo ln -s /snap/bin/certbot /usr/bin/certbot`\
Get Certificates using Certbot:\
`sudo certbot --nginx`\
**Question 1:** Which names would you like to activate HTTPS for?\
Enter to select all, type a number to select one, type 'c' to cancel procedure.\
**Question 2:** What would you like to do?\
Type '1' to refresh certificate, type '2' to renew and replace the certificate (option 2 has a max of 5 per week).\
**Question 3:** Please choose whether or not to redirect HTTP traffic to HTTPS, removing HTTP access.\
If this question appears, type '1' if http access is still allowed, type '2' if you want the website to only allow https (recommended).\
Create a backup of the nginx file before selecting option 2.

### Step 9: VNC
**Allows you to remotely connect to your Raspberry Pi without needing an external monitor and keyboard in the future.**
1. Start VNC Server on your Raspberry Pi
1. Install VNC Viewer on whatever device you wish
1. Create a VNC account, connect by using the account credentials of the Raspberry Pi

## Updating Project

### Script:
```
#!/bin/bash
sudo systemctl disable (homesite name).service
sudo systemctl stop (homesite name).service
cd ~/dev/(repository name)
git pull
source (homesite name)/bin/activate
pip install -r requirements.txt
sudo systemctl start (homesite name).service
sudo systemctl enable (homesite name).service
```
Make script executable:\
`sudo chmod +x (script filename).sh`

### Renew Certificate:
Get Certificates using Certbot:\
`sudo certbot --nginx`\
**Question 1:** Which names would you like to activate HTTPS for?\
Enter to select all, type a number to select one, type 'c' to cancel procedure.\
**Question 2:** What would you like to do?\
Type '1' to refresh certificate, type '2' to renew and replace the certificate (option 2 has a max of 5 per week).\
**Question 3:** Please choose whether or not to redirect HTTP traffic to HTTPS, removing HTTP access.\
If this question appears, type '1' if http access is still allowed, type '2' if you want the website to only allow https (recommended).\
Create a backup of the nginx file before selecting option 2.