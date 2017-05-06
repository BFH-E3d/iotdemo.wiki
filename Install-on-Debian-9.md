## Install dependancies

### nginx
```bash
$ sudo apt install nginx
```
If you see an error, launch journalctl

```bash
$ sudo journalctl -xe
May 05 15:04:28 iotdemo.bfh.ch systemd[1]: Binding to IPv6 address not available since kernel does not support IPv6.
May 05 15:04:28 iotdemo.bfh.ch systemd[1]: /lib/systemd/system/kresd.socket:7: Failed to parse address value, ignoring: [::1]:53
```

Our vps doesn't support IPv6, so we need to edit `/etc/nginx/sites-enabled/default` and !comment! the line:
```
#listen [::]:80 default_server;
```

Don't forget to re-run `apt install nginx`

### Others

```bash
sudo apt install git curl
sudo install nodejs npm 
# Geodjango libraries
sudo apt install python3-venv python3-pip binutils libproj-dev gdal-bin libgeoip1 python-gdal libsqlite3-mod-spatialite
```

### Create user

```
sudo adduser    --system    --shell /bin/bash     --disabled-password      django

```
### Create our website

```bash
$ sudo su django
$ cd
$ mkdir sites
$ mkdir sites/iotdemo.bfh.ch
$ cd sites/iotdemo.bfh.ch
$ python3 -m venv ../virtualenv
$ git clone https://github.com/BFH-E2d/iotdemo.git source
$ ../virtualenv/bin/pip install wheel
$ ../virtualenv/bin/pip install gunicorn
$ ../virtualenv/bin/pip install -r requirements.txt
$ ../virtualenv/bin/python manage.py migrate
$ ../virtualenv/bin/python manage.py collectstatic
$ exit

```

## Nginx config

Put
```
server {
	listen 80;
	server_name iotdemo.bfh.ch;

	location /static {
		alias /home/django/sites/iotdemo.bfh.ch/static;
	}

	location / {
		proxy_set_header Host $host;
		proxy_pass http://unix:/tmp/iotdemo.bfh.ch.socket;
	}
}
```

in /etc/nginx/sites-available/iotdemo.bfh.ch



```
$ sudo unlink /etc/nginx/sites-enabled/default
$ sudo ln -s /etc/nginx/sites-available/iotdemo.bfh.ch /etc/nginx/sites-enabled/iotdemo.bfh.ch
$ sudo service nginx restart
```


## Systemd config
```
sudo vim /etc/systemd/system/gunicorn-iotdemo.bfh.ch.service
```

with:
```
[Unit]
Description=Gunicorn server for iotdemo.bfh.ch

[Service]
Restart=on-failure
User=django
Environment=DJANGO_SECRET_KEY=REPLACE_ME_BY_A_GENERATED_SECRET_KEY
Environment=DJANGO_ALLOWED_HOSTS=iotdemo.bfh.ch
WorkingDirectory=/home/django/sites/iotdemo.bfh.ch/source
ExecStart=/home/django/sites/iotdemo.bfh.ch/virtualenv/bin/gunicorn \
  --bind unix:/tmp/iotdemo.bfh.ch.socket \
    iotdemo.wsgi:application

[Install]
WantedBy=multi-user.target
```
We need to protect the secret key:
```bash
$ sudo chmod 640 /etc/systemd/system/gunicorn-iotdemo.bfh.ch.service 
```

And finally:

```bash
$ sudo systemctl start gunicorn-iotdemo.bfh.ch.service
$ sudo systemctl enable gunicorn-iotdemo.bfh.ch.service
```

## HTTPS with let's encrypt
Note: This script modify the content of /etc/nginx/sites-available/iotdemo.bfh.ch
```bash
sudo apt install certbot
sudo apt install python-certbot-nginx
sudo certbot --nginx
```
We can check if everything is ok by:
```
$ sudo certbot renew --dry-run
```
And as we didn't want to renew the certificate manually, we create `/etc/systemd/system/certbot.service`


```
[Unit]
Description=Twice daily renewal of Let's Encrypt's certificates

[Timer]
OnCalendar=0/12:00:00
RandomizedDelaySec=1h
Persistent=true

[Install]
WantedBy=timers.target
```

And then:

```bash
$ sudo systemctl start certbot.service
$ sudo systemctl enable certbot.service
```
