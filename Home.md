Welcome to the InstallingOpenstackManually wiki!

# 1- Infrastructure


![Infra](https://github.com/abbakabir/InstallingOpenstackManually/blob/master/multinode1.png)

HW Config:

- System
```
Controller:
Virtual	      Recommended  Actual						
VCPU (cores)	 1-2+	     2
RAM	         4+ GB	     6						
Primary Disk	 10+ GB	     20	
```

```
Compute1:
Virtual	      Recommended  Actual						
VCPU (cores)	 1-2+	     2
RAM	         4+ GB	     6						
Primary Disk	 10+ GB	     20	
```

```
Storage1:
Virtual	      Recommended  Actual						
VCPU (cores)	 1-2+	     2
RAM	         4+ GB	     6						
Primary Disk	 10+ GB	     20	
```
- Configure Adapter
```
VirtualBox Host-Only Network Ethernet Adapter #2	 
IPv4 Addr: 10.0.0.1 
IPv4 Net Mask: 255.255.255.0	
DHCP Disabled	
```
```
NAT   Network ProviderNetwork1										
CIDR	203.0.113.0/24.                  DHCP Disabled
```

```
NAT        Network NatNetwork1
CIDR	     10.10.10.0/24.              DHCP Enabled
```

```
Network Interfaces										

Interface: Adapter 1	  
Network: Management	
OS Name: eth0	      
Config Type: static	      
IP Addr: 10.0.0.11	
Netmask: 255.255.255.0	
Gateway: 10.0.0.1	    
DNS Server: 8.8.8.8	     
VirtualBox Network Name: Host Only Adapter #2	

Interface: Adapter 2	  
Network: Provider	
OS Name: eth1	      
Config Type: manual	      
IP Addr: ---	
Netmask: ---	
Gateway: ---	    
DNS Server: ---	     
VirtualBox Network Name: NAT Network ProviderNetwork1
Promiscuous Mode: Allow All	

Interface: Adapter 3	  
Network: Internet	
OS Name: wlan0	      
Config Type: NetworkManager	      
IP Addr: DHCP	
Netmask: DHCP	
Gateway: DHCP	    
DNS Server: DHCP	     
VirtualBox Network Name: NAT Network NatNetwork1	
```

```
Operating System	
Name:  Ubuntu Server 16.04 LTS
```


Network Environment:
```				 		
Network      Type	CIDR	        Gateway	       Default Interface					
Management   Network	10.0.0.0/24	10.0.0.1	         eth0		
Provider     Network	203.0.113.0/24	203.0.113.1      eth1
```

```
Passwords:			

Description	                      Parameter	           Value		

- SQL Database 'root' Password	      MySQL_root	           openstack		
- 'admin' User Password	              ADMIN_PASS	           openstack			
- Database password for Cinder	      CINDER_DBPASS        openstack			
- 'cinder' User Password	              CINDER_PASS	   openstack		
- Database password for Horizon	      DASH_DBPASS	   openstack						
- 'demo' User Password	              DEMO_PASS	           openstack						
- Database password for Glance	      GLANCE_DBPASS	   openstack						
- 'glance' User Password	              GLANCE_PASS	   openstack				
- Database password for Keystone	      KEYSTONE_DBPASS	   openstack		
- Secret for metadata server	      METADATA_SECRET	   openstack			
- Database Password for Neutron	      NEUTRON_DBPASS	   openstack			
- 'neutron' User Password	      NEUTRON_PASS	   openstack			
- Database Password for Nova	      NOVA_DBPASS	   openstack						
- 'nova' User Password	              NOVA_PASS	           openstack						
- 'placement' User Password	      PLACEMENT_PASS	   openstack						
- RabbitMQ Password for 'openstack'   RABBIT_PASS	   openstack	
```

```
Host Addresses				
Name	        IPv4 Address	Netmask	        DNS Name server	
controller	10.0.0.11	255.255.255.0	8.8.8.8	
compute1 	10.0.0.31	255.255.255.0	8.8.8.8	
storage1	        10.0.0.41	255.255.255.0	8.8.8.8
```

```
Host SSH Users				
Host            Username      Password		
controller	shaka	       openstack		
compute1        shaka	       openstack	
storage1        shaka	       openstack	
```

```

Default Ports								
Description	                  Service	Port					
Horizon Dashboard unencrypted	     HTTP	80					
SSL Enabled Services	             HTTPS	443						
Block Storage iSCSI target.   iSCSI Target	3260						
Common SQL Database      	   MariaDB	3306						
Message Broker (AMPQ traffic)	  RabbitMQ	5672						
Block Storage Endpoints   	    Cinder	8776						
Compute Endpoints	              Nova	8774						
Compute API	                      Nova	8775						
Compute API	                      Nova	8773						
Compute VM consoles      	      Nova	5900-5999						
Compute VNC Proxy (browsers)	      Nova	6080						
Compute VNC Proxy (clients)  	      Nova	6081						
Compute HTML5 console	              Nova	6082						
Identity Service admin endpoint	  Keystone 	35357						
Identity Service public endpoint  Keystone	5000						
Image Service API	            Glance	9292						
Image Service Registry	            Glance	9191						
Networking Service	           Neutron	9696	
```


# 2- Prep of Nodes:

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

c- Configure 'sudo' access for user shaka	

```
sudo su	 	 	 	 	 					
visudo	 	
 	 	 	 					
add following line at the bottom of the file:	
									
shaka ALL=(ALL) NOPASSWD:ALL	 	 	 	 	 					

save, exit and run sudo su again to test
```


d- Verify network configuration:

```
ifconfig
ip a
ping -c 3 openstack.org	 	 	 	 	 					
ping -c 3 compute1	 	 	 	 	 					
ping -c 3 block1	 	 	 	 	 					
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
g- Install and Configure Network Time Protocol

```
Install and Configure Components										
sudo su	 	 	 	 	 					
apt install chrony
```

- On NTP Server(Controller here) :
```
Edit /etc/chrony/chrony.conf:										
set server to your Orgaznization's NTP Server, if you have one 
set allow to 10.0.0.0/24	
save and quit		
```
- On NTP Client(Compute and Storage Nodes here) :
```
Edit /etc/chrony/chrony.conf:										
set server to controller								
server controller iburst										
comment out pool 2.debian.pool.ntp.org offline iburst line.			
save and quit	
```

```
Restart chrony service:										
service chrony restart
```

```
Verify:	
chronyc sources	 	 	 	 	 					
```
# 3- Installation of Openstack Components

a- Install Basic OpenStack Packages on All Nodes

```
sudo su										
apt install software-properties-common										
add-apt-repository cloud-archive:pike										
apt update && apt dist-upgrade										
reboot										
apt install python-openstackclient
```

b- Install and Configure SQL Database - MariaDB on Controller

c- Install and Configure Message Queue - RabbitMQ on Controller

d- Install and Configure Memcached on Controller

e- Install and Configure ETCD on Controller

f- Install and Configure Keystone - Identity Management on Controller		

g- Install and Configure Glance - Image Service on Controller

h- Install and Configure Nova (Compute Service) on Controller and Compute1

i- Install and Configure Neutron (Network Service) on Controller Node and Compute1

j- Install and Configure Cinder - Block Storage Service on storage1 and Controller Nodes

h- Install and Configure Horizon Dashboard on Controller

			