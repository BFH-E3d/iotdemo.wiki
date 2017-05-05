## Install dependancies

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
