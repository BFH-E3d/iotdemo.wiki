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
$ ../virtualenv/bin/pip install -r requirements.txt
$ ../virtualenv/bin/python manage.py migrate
$ ../virtualenv/bin/python manage.py collectstatic
$ exit
```

```
$ sudo unlink /etc/nginx/sites-enabled/default
$ sudo ln -s /etc/nginx/sites-available/iotdemo.bfh.ch /etc/nginx/sites-enabled/iotdemo.bfh.ch
$ sudo service nginx restart
```
