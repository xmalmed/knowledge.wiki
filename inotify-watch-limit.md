`sysctl fs.inotify.max_user_watches`

Add to `/etc/sysctl.conf`

`fs.inotify.max_user_watches=524288`

Restart: `sysctl -p`