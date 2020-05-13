# Fedora 32:
https://computingforgeeks.com/how-to-install-docker-on-fedora/

https://github.com/docker/compose/releases

## Fixes

**cgroup**

`$ sudo grubby --update-kernel=ALL --args="systemd.unified_cgroup_hierarchy=0"`

or

`sudo mkdir /sys/fs/cgroup/systemd`
`sudo mount -t cgroup -o none,name=systemd cgroup /sys/fs/cgroup/systemd`

** firewalld **

* https://github.com/docker/for-linux/issues/955
* firewall-cmd --permanent --zone=trusted --add-interface=docker0
  firewall-cmd --reload

## Alternatives: 
Podman

## Problems
Docker-compose - no access to internet from created network

To enable to see another containers in the same network:

* `sysctl net.bridge.bridge-nf-call-arptables=1`
* `sysctl net.bridge.bridge-nf-call-ip6tables=1`
* `sysctl net.bridge.bridge-nf-call-iptables=1`

or add it to:

`/etc/sysctl.conf`

`# libvirt: https://wiki.libvirt.org/page/Net.bridge.bridge-nf-call_and_sysctl.conf`

* `net.bridge.bridge-nf-call-iptables=0`
* `net.bridge.bridge-nf-call-ip6tables=0`
* `net.bridge.bridge-nf-call-arptables=0`


## net forward
* `sysctl net.ipv4.ip_forward=1`
* `sysctl net.ipv6.ip_forward=1`
* `sysctl net.ipv4.conf.all.forwarding=1`

Can be set in `/etc/sysctl.conf`


## Firewalld and iptable

https://github.com/docker/for-linux/issues/955
```
firewall-cmd --permanent --zone=trusted --add-interface=docker0
firewall-cmd --reload
```

iptable - rules, show: `sudo iptables -L`

firewalld (Dynamic Firewall Manager) tool provides a dynamically managed firewall. The tool enables network/firewall zones to define the trust level of network connections and/or interfaces. It has support both for IPv4 and IPv6 firewall settings. Also, it supports Ethernet bridges and allow you to separate between runtime and permanent configuration options. Finally, it supports an interface for services or applications to add firewall rules directly.

To disable firewalld, execute the following command as root or using sudo:

`systemctl disable firewalld;`

`firewall-cmd` for manipulation


## Also check `/etc/docker/daemon.json`


## Not working fix

`sudo pkill docker`

`sudo iptables -t nat -F`

`sudo ifconfig docker0 down`

`sudo brctl delbr docker0`

## Unknow DNS in containers
list od dns:

* `( nmcli dev list || nmcli dev show ) 2>/dev/null | grep DNS`
* `fgrep hosts: /etc/nsswitch.conf `
* `cat /etc/resolv.conf `

Add DNS to `/etc/docker/daemon.json` and restart all docker services

```
{
  "dns": ["10.140.26.10", "8.8.8.8"] // 10.140.26.10 is value of your dns
}
```







