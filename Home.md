Welcome to the InstallingOpenstackManually wiki!

1- Infrastructure

![Infra](https://github.com/abbakabir/InstallingOpenstackManually/blob/master/multinode1.png)

2- Prep of Nodes:

a- On controller, compute1 and storage1 set up /etc/network/interfaces:

- Management Network :

```
 auto eth0
 iface eth0 inet dhcp
```
- Provider Network : 

```
auto eth1
iface eth1 inet static
  address <node ip address>
  netmask <network mask>
  dns-nameservers 8.8.8.8
```

- Internet Network (For Controller and Compute Node): 

```
auto eth2
iface eth2 inet manual
  up ip link set dev eth2 up
  down ip link set dev eth2 down
```

b- Setup /etc/hosts :

```
10.0.0.11 controller
10.0.0.31 compute1
10.0.0.32 compute2
10.0.0.41 block1
10.0.0.100 deployment
```
c- On Each Node, configure GRUB to enable standard Network Interface Names:

Edit /etc/default/grub and modify :
```
GRUB_CMDLINE_LINUX to “net.ifnames=0 biosdevname=0”
```
Run as superuser : 
```
update-grub
reboot 
```

d- On controller run following commands as superuser:

```
apt update -y
apt upgrade -y
apt install -y python python-simplejson glances vim
```

e- On compute1 run following commands as superuser:

```
apt update -y
apt upgrade -y
apt install -y python python-simplejson glances
echo "configfs" >> /etc/modules
update-initramfs -u
systemctl daemon-reload
```
f- On storage Nodes run following commands as superuser: (/dev/xdby already exist for disk to be use by cinder)

```
apt update -y
apt upgrade -y
apt install -y python python-simplejson glances
apt install -y lvm2 thin-provisioning-tools
pvcreate /dev/sdc
vgcreate cinder-volumes /dev/sdc
echo "configfs" >> /etc/modules
update-initramfs -u
systemctl daemon-reload
```
g- Verify network configuration:

```
ifconfig
ip a
ping
```