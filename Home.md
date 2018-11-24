Welcome to the InstallingOpenstackManually wiki!

1- Infrastructure

![Infra](https://github.com/abbakabir/InstallingOpenstackManually/blob/master/multinode1.png)

2- Prep of Nodes:

a- Configuration of Network interfaces :

- Management Network :

Controller, Compute1, Storage1:

```
 auto eth0
 iface eth1 inet dhcp
```
- Provider Network : 

Controller:

```
auto eth1
iface eth1 inet static
  address 10.0.0.11
  netmask 255.255.255.0
  dns-nameservers 8.8.8.8
```

Compute1:

Storage1:


- Internet Network : 

Controller:
```
auto eth2
iface eth2 inet manual
  up ip link set dev eth2 up
  down ip link set dev eth2 down
```


Compute1:

Storage1:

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
```


