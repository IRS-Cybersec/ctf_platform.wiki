
## Dependencies
- [Nodejs](https://nodejs.org/en/)
- [MongoDB](https://docs.mongodb.com/manual/installation/)
- A web server (we will be using [Nginx](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/) here)

## Get and Move Stuff To the Right Places
We are going to assume we are on an **Ubuntu Server**. We will be creating a folder called "ctf_platform" in the web server folder (`/var/www`) and dump everything there

We will set-up the **API first** as the client needs to be built manually later on to point to the right API address
```bash
mkdir /var/www/ctf_platform && mkdir /var/www/ctf_platform/api && mkdir /var/www/ctf_platform/client

git clone https://github.com/IRS-Cybersec/ctf_platform.git
cd ctf_platform
cp -a api/. /var/www/ctf_platform/api
```

## Setting Up The API
```bash
cd /var/www/ctf_platform/api
npm i
```

**Important:** Change `SECRET=` and `SALT=` inside `.env` to any **secure random value** (can be any length)
```bash
openssl rand -base64 32 # use something to generate the secure random
nano .env # use anything to edit the values inside .env 
```

We will be using `pm2` to run the API. Please ensure that `MongoDB` Server is running so that the API can connect to itr
```bash
npm i pm2 -g
pm2 start api.js
```
And the api is now running on `localhost:20001`!

## Setting up Nginx Reverse Proxy to the API
```bash
cd /etc/nginx/sites-available
nano ctf
```
You can use the following example config:
```bash
upstream ctfx { 
    server 127.0.0.1:20001; keepalive 4;
}
limit_req_zone $binary_remote_addr zone=ctfapilimit:20m rate=5r/s; #To partly prevent people from DDOSing the API
server {
   listen 80;
   listen [::]:80;

    server_name api.YOUR_SERVER_DOMAIN.com; # <--- Replace this with your domain!!!

    # This is the path where profile pictures will be hosted by default (i.e /var/www/ctf_platform/static/uploads/profile/
    # Please ensure that this is an EXISTING FOLDER
    location /uploads/profile/ {
        root /var/www/ctf_platform/static;
        try_files $uri /uploads/profile/default.webp; #Replace this path with where you host your default profile picture
    }
    location / {
        limit_req zone=ctfapilimit burst=10;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $http_host;
        proxy_pass http://ctfx;
        proxy_redirect off;

        #To provide websockets support for the live scoreboard
        proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
    }
}
```

Then link the virutal host config & restart nginx
```bash
sudo ln -s /etc/nginx/sites-available/ctf /etc/nginx/sites-enabled/
nginx -t #Make sure there are no errors in the nginx config file
systemctl restart nginx
```
And now your API will be accessible at `api.YOUR_SERVER_DOMAIN.com`. Remember this as we have to point the client to it later on.

## Setting up the client
- First, open `/client/public/index.html` in any editor.
- Edit `window.ipAddress` to `api.YOUR_SERVER_DOMAIN.com` and set `window.production` to `true`
- Change any other thing you want about the client, such as the CTF title to your CTF's name etc.
- When ready, run the following to build the client:
```bash
cd client
npm run build
```
- The built static files are placed in `/client/build/`. 
- We will copy them to where we want to host the files and deliver them using nginx
```bash
cp -a build/. /var/www/ctf_platform/client
```

## Setup Nginx to Deliver The Client Files
```bash
cd /etc/nginx/sites-available
nano ctf
```
You can add the following example config to the bottom of your config:
```
server {
   listen 80;
   listen [::]:80;

    root /var/www/ctf_platform/client;

    server_name YOUR_DOMAIN_NAME; # <--- Replace this with your domain name!!!

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Then link the virutal host config & restart nginx
```bash
sudo ln -s /etc/nginx/sites-available/ctf /etc/nginx/sites-enabled/
nginx -t #Make sure there are no errors in the nginx config file
systemctl restart nginx
```

Congratulations! The platform should now be accessible at `YOUR_DOMAIN_NAME` which connects to `api.YOUR_SERVER_DOMAIN.com` for the API. If you want HTTPS , you can consider looking at installing and setting up [Certbot](https://certbot.eff.org/) or [acme.sh](https://github.com/acmesh-official/acme.sh).

## Remarks
In order to get an admin account, you will have to manually use the Mongo shell to set a user's `type` to `2`. Example:
```bash
mongo # Open mongosh
use ctf # Switch to the platform's database
db.users.updateOne({username: "USER", {$set: {type: 2}}) # Replace USER with the account you want to make an admin
```

You can change the path where you want to host profile pictures inside the admin panel. (Admin > Users > Profile Upload Path)