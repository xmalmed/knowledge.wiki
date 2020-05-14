# Fedora archive
http://mirrors.fedoraproject.org/

# Mount home
Edit `sudo vim /etc/fstab` like 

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
* 



### Install
* docker-compose
* vlc
* gimp
* inkscape
* audacity
* gitkraken - https://www.gitkraken.com/download/linux-rpm
* idea
* slack - https://slack.com/intl/en-cz/downloads/linux
* gnome-tweaks
* vim
* remmina
* tigervnc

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

