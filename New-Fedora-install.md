# Fedora archive
http://mirrors.fedoraproject.org/

# sshd
`sudo systemctl enable sshd`
`sudo systemctl start sshd`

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
    * Do not forget to change cgroup:
    * `sudo sed -i '/^GRUB_CMDLINE_LINUX/ s/"$/ systemd.unified_cgroup_hierarchy=0"/' /etc/default/grub`
    * `sudo grub2-mkconfig -o /boot/efi/EFI/fedora/grub.cfg`
    * reboot
* Postgress
  * https://computingforgeeks.com/how-to-install-postgresql-on-fedora/
  * `sudo dnf install libpq-devel` (needed for bundle install)
* RVM 
  * https://rvm.io/rvm/install
  * re-install ruby versions: `rvm remove 2.1.3`; `rvm install 2.1.3` 
  * `rvm --default use 2.1.3`
* `rvm use 2.1.3`
  * `gem install bundler -v 1.17.3`
  * `bundle install` at clound_console_rails.
    * ? rvm pkg install openssl ?, rvm reinstall all --force ?
* github: aws_federation_tool
  * git pull
  * pip install -r requirements.txt
* AWS CLI
  * https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-linux.html
* VPN - Multi-protocol VPN client(openconnect -installed) -> Palo Alto Networks GlobalProtect



### Install
* docker-compose
* vlc
* gimp
* inkscape
* audacity
* gitkraken - https://www.gitkraken.com/download/linux-rpm
* idea
* gnome-tweaks
* vim, gvim, nano
* remmina
* tigervnc
* tigervnc-server
* htop
* nautilus-image-converter
* Tor

### Install with Flathub 
* Discord
* Slack
* Teams

### sync
/etc/hosts: 192.168.0.101 madness

crontab -e: 0 20 * * * /home/malmed/bin/rsync-madness.sh


### zsh
chsh -> install

chsh -s `which zsh`



### App launcher
/usr/share/applications (all users)
~/.local/share/applications (malmed user) -> home setting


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

