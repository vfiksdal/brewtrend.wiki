# Introduction
The built-in webserver is suitable for in-house use.. But sometimes it's nice to check up on your brew on your smartphone or other devices which are not part of your LAN. In order to host brewtrend you should place it behind a production-grade webserver, encrypt access and enforce username/password login.

## Install NGINX with Let's Encrypt for https
Install necessary packages:
```
sudo apt-get install nginx-light python3-certbot-nginx
```

Generate certificates and set up certbot for nginx (Change brewtrend.mydomain.com to match your FQDN):
```
sudo certbot --nginx -d brewtrend.mydomain.com --post-hook "/usr/sbin/service nginx restart"
```

And thats it for the webserver. Certbot will keep updating your certs for you automatically :-)

## Install brewtrend to a system path
Optional - Check out a fresh copy of brewtrend:
```
git clone https://github.com/vfiksdal/brewtrend.git
```

Move it to a shared path:
```
sudo mv brewtrend /usr/local/share/
```

## Install uWSGI
Install the application container with python3 plugin:
```
sudo apt-get install uwsgi uwsgi-plugin-python3
```

Make a symlink from loader to index:
```
ln -sf /usr/local/share/brewtrend/brewtrend.py /usr/local/share/brewtrend/index.py
```

Create a simple application wrapper for brewtrend (In the folder you want to host it from):
```
nano /usr/local/share/brewtrend/wsgi.py
```

Paste in the following code snippet and save the file:
```
from index import server as application
if __name__ == '__main__':
    application.run()
```

Create a uWSGI configuration (In the folder you want to host it from):
```
nano /usr/local/share/brewtrend/wsgi.ini
```

Paste in the following code snippet and save the file:
```
[uwsgi]
module = wsgi
master = true
processes = 4
socket = index.sock
chmod-socket = 660
vacuum = true
die-on-term = true
```

Now you can test if uWSGI actually works (Press CTRL+C to cancel):
```
cd /usr/local/share/brewtrend/
uwsgi --force-cwd /usr/local/share/brewtrend/ --plugin python3 --ini wsgi.ini
```

## Setting up uWSGI as a service
Create a systemd service file:
```
sudo nano /etc/systemd/system/brewtrend.service
```

And paste in the following snippet:
```
[Unit]
Description=uWSGI service for brewtrend
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/usr/local/share/brewtrend/
ExecStart=/usr/bin/uwsgi --force-cwd /usr/local/share/brewtrend/ --plugin python3 --ini wsgi.ini

[Install]
WantedBy = multi-user.target
```

Allow the user/group defined in the service file to create a socket in the folder
```
sudo chown www-data:www-data /usr/local/share/brewtrend
```


Enable service at boot, and start it
```
sudo systemctl enable brewtrend
sudo systemctl start brewtrend
```

Now check if the uWSGI service is running properly:
```
sudo systemctl start brewtrend
```

## Host the service with NGINX
Edit the nginx site-configuration, typically:
```
sudo vi /etc/nginx/sites-enabled/default
```

Add the following block before the existing block (Change brewtrend.mydomain.com to match your FQDN):
```
server {
    listen [::]:443 ssl ipv6only=on;
    listen 443 ssl;

    server_name brewtrend.mydomain.com;
    location / {
        include uwsgi_params;
        uwsgi_pass unix:/usr/local/share/brewtrend/index.sock;
    }
    ssl_certificate /etc/letsencrypt/live/brewtrend.mydomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/brewtrend.mydomain.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}
```

You can also consider removing the remaining blocks in the configuration, allowing access to port 80 from your LAN, etc.

Now restart your webserver, check its status and try to load the internet-enabled site on your FQDN
```
sudo systemctl enable brewtrend
sudo systemctl start brewtrend
```

## Restrict access with authentication
For basic http authentication we use apache2-utils, so start by installing it:
```
sudo apt-get install apache2-utils
```

Now we can create the password file for the first user. Remember to remove the `-c` option if you want to add additional users.
```
sudo htpasswd -c /etc/apache2/.htpasswd user1
```

Edit the nginx site-configuration again:
```
sudo vi /etc/nginx/sites-enabled/default
```
And add the following lines to your server-block:
```
auth_basic "BrewTrend";
auth_basic_user_file /etc/apache2/.htpasswd;
```

This would make the entire service protected by this password, both webinterface and device-update so you must update your devices with a username and password.