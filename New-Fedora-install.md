# Fedora archive
http://mirrors.fedoraproject.org/

# Mount home
Edit `sudo cat /etc/fstab` like 

`/dev/sdb1		/home		ext4		defaults		0 2`

Locate disks by `sudo fdisk --list`

# Add 3rd repositories
https://rpmfusion.org/

Allow another repos in Fedora (chrome, pycharm, ...)

# Need to do

* Firefox -> login
* Docker
  * https://computingforgeeks.com/how-to-install-docker-on-fedora/
  * https://docs.docker.com/engine/install/fedora/
  * issue: Service 'web' failed to build: cgroups: cgroup mountpoint does not exist: unknown
    fix:
    `sudo mkdir /sys/fs/cgroup/systemd`
    `sudo mount -t cgroup -o none,name=systemd cgroup /sys/fs/cgroup/systemd`
  * https://github.com/docker/for-linux/issues/955
  * firewall-cmd --permanent --zone=trusted --add-interface=docker0
    firewall-cmd --reload
*


### Install
* docker-compose
* vlc
* gimp
* inkscape
* audacity
* gitkraken
* idea
* slack - https://slack.com/intl/en-cz/downloads/linux

### App launcher
/usr/share/applications

**idea.desktop**
```
[Desktop Entry]
Name=Idea
StartupWMClass=Idea
Exec=/opt/idea/bin/idea.sh
Icon=/opt/idea/bin/idea.png
Type=Application
StartupNotify=false
Categories=idk;
```

