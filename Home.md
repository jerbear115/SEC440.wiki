Welcome to the SEC440-Jeremy B wiki!

**********Vyos01 Configurations:**********    
#set interfaces ethernet eth0 address 10.0.17.112/24   
#set interfaces ethernet eth0 description SEC440-WAN   
#set interfaces ethernet eth1 address 10.0.5.2/24   
#set interfaces ethernet eth1 description LAN      
#set system gateway-address 10.0.17.2/24    
#set system name-server 10.0.17.2/24   

(Configure NAT and DNS forwarding for LAN **Repeat for each segment WAN, DMZ etc**)       
#set nat source rule 10 description “NAT FROM DMZ to WAN”     
#set nat source rule 10 outbound-interface eth0        
#set nat source rule 10 source address 10.0.5.0/24    
#set nat source rule 10 translation address masquerade  

DNS Forwarding:   
#set service dns forwarding listen-on eth0    
#set service dns forwarding listen-on eth1   
#set service dns forwarding listen-on eth2  

NAT Destination rules:
#set nat destination rule 10 decsription "forward http"   
#set nat destination rule 10 destination address 10.0.5.100/24   
#set nat destination rule 10 inbound-interface eth0  
#set nat destination rule 10 protocol tcp   
#set nat destination rule 10 translation address 10.0.5.100/24    
#set nat destination rule 11 description "ssh forward"     
#set nat destination rule 11 destination address 10.0.5.100/24   
#set nat destination rule 11 inbound-interface eth0  
#set nat destination rule 11 protocol tcp   
#set nat destination rule 11 translation address 10.0.5.100/24 
commit    
save     

(Setup VRRP Master)       
#set interfaces ethernet eth0 vrrp vrrp-group 162 advertise-interval '1'     
#set interfaces ethernet eth0 vrrp vrrp-group 162 preempt 'true'   
#set interfaces ethernet eth0 vrrp vrrp-group 162 priority '100'   
#set interfaces ethernet eth0 vrrp vrrp-group 162 sync-group 'wansync-group12'    
#set interfaces ethernet eth0 vrrp vrrp-group 162 virtual-address '10.0.17.82'    
#set interfaces ethernet eth1 vrrp vrrp-group 10 advertise-interval '1'    
#set interfaces ethernet eth1 vrrp vrrp-group 10 preempt 'true'     
#set interfaces ethernet eth1 vrrp vrrp-group 10 priority '100'    
#set interfaces ethernet eth1 vrrp vrrp-group 10 sync-group 'lansync-group12'    
#set interfaces ethernet eth1 vrrp vrrp-group 10 virtual-address '10.0.5.1/24'     

(Allow vrrp through LAN interface)    
#set firewall name internal rule 10 action 'accept'     
#set firewall name internal rule 10 description 'Allow LAN'     
#set firewall name internal rule 10 protocol 'vrrp'     
#set firewall name internal rule 10 source address '10.0.5.2'    
***

**********Vyos02 Configurations:**********    
#set interfaces ethernet eth0 address 10.0.17.62/24   
#set interfaces ethernet eth0 description SEC440-WAN   
#set interfaces ethernet eth1 address 10.0.5.3/24   
#set interfaces ethernet eth1 description LAN      
#set system gateway-address 10.0.17.2/24    
#set system name-server 10.0.17.2/24   

(Configure NAT forwarding for LAN **Repeat for each segment WAN, DMZ etc**)       
#set nat source rule 10 description “NAT FROM DMZ to WAN”     
#set nat source rule 10 outbound-interface eth0        
#set nat source rule 10 source address 10.0.5.0/24    
#set nat source rule 10 translation address masquerade  
#set service dns forwarding listen-on eth1    

NAT Destination rules:
#set nat destination rule 10 description "forward http"   
#set nat destination rule 10 destination address 10.0.5.100/24   
#set nat destination rule 10 inbound-interface eth0  
#set nat destination rule 10 protocol tcp   
#set nat destination rule 10 translation address 10.0.5.100/24   
#set nat destination rule 11 description "ssh forward"    
#set nat destination rule 11 destination address 10.0.5.100/24   
#set nat destination rule 11 inbound-interface eth0  
#set nat destination rule 11 protocol tcp   
#set nat destination rule 11 translation address 10.0.5.100/24 
commit    
save       

(Setup VRRP slave)   
#set interfaces ethernet eth0 vrrp vrrp-group 162 advertise-interval '1'     
#set interfaces ethernet eth0 vrrp vrrp-group 162 preempt 'true'   
#set interfaces ethernet eth0 vrrp vrrp-group 162 priority '150'   
#set interfaces ethernet eth0 vrrp vrrp-group 162 sync-group 'wansync-group12'    
#set interfaces ethernet eth0 vrrp vrrp-group 162 virtual-address '10.0.17.82'    
#set interfaces ethernet eth1 vrrp vrrp-group 10 advertise-interval '1'    
#set interfaces ethernet eth1 vrrp vrrp-group 10 preempt 'true'     
#set interfaces ethernet eth1 vrrp vrrp-group 10 priority '150'    
#set interfaces ethernet eth1 vrrp vrrp-group 10 sync-group 'lansync-group12'    
#set interfaces ethernet eth1 vrrp vrrp-group 10 virtual-address '10.0.5.1/24'   

(Allow vrrp through LAN interface)    
#set firewall name internal rule 10 action 'accept'     
#set firewall name internal rule 10 description 'Allow LAN'     
#set firewall name internal rule 10 protocol 'vrrp'     
#set firewall name internal rule 10 source address '10.0.5.3'   


**************Web01 Configs:**************     
Setup networking:    
#sudo nano /etc/sysconfig/network-scripts/ifcfg-ens192    
BOOTPROTO=static    
ONBOOT=yes   
IPADDR=10.0.5.100    
PREFIX=24   
GATEWAY=10.0.5.1    
DNS1=10.0.5.1    
save  
   
#sudo adduser jeremy    
#sudo passwd jeremy   
#sudo usermod -aG wheel jeremy   

Setup webpage:   
httpd/conf.d#sudo rm -f welcome.conf   
#sudo nano index.html     
Jeremy-Web01!   
save   
#Sudo systemctl restart httpd    

Edit firewall to allow http and ssh:   
#sudo firewall-cmd -permanent --add-port=80/tcp    
#sudo firewall-cmd -permanent --add-port=22/tcp   
#sudo firewall-cmd --reload   

**Pacemaker Configs:**  
#sudo yum install -y httpd  
#sudo nano /var/www/html/index.html   
Web01-jeremy!
SAVE

#sudo nano /etc/hosts   
10.0.5.100 NODE1  
10.0.5.101 NODE2   
SAVE  
       
#sudo yum install -y pacemaker pcs  
#sudo systemctl start pcsd.service  
#sudo systemctl enable pcsd.service   
#sudo passwd  hacluster (enter new password)     
#sudo pcs cluster auth NODE1 NODE2   
#sudo pcs cluster setup --name cluster_name NODE1 NODE2  
#sudo pcs cluster start --all   
   
#sudo pcs resource create cluster_ip ocf:heartbeat:IPaddr2 ip=10.0.5.101 cidr_netmask=24 op monitor interval=30s   
#sudo pcs resource create apache ocf:heartbeat:apache configfile=/etc/httpd/conf/httpd.conf  
 statusurl="http://localhost/server-status" op monitor interval=1min    
#sudo pcs constraint colocation add apache with cluster_ip INFINITY   
#sudo pcs constraint order cluster_ip then apache   
#sudo pcs constraint   
#sudo pcs status   

**************Web02 Configs:**************     
Setup networking:    
#sudo nano /etc/sysconfig/network-scripts/ifcfg-ens192    
BOOTPROTO=static    
ONBOOT=yes   
IPADDR=10.0.5.101     
PREFIX=24   
GATEWAY=10.0.5.1    
DNS1=10.0.5.1    
save  
   
#sudo adduser jeremy    
#sudo passwd jeremy   
#sudo usermod -aG wheel jeremy   

Setup webpage:   
httpd/conf.d#sudo rm -f welcome.conf   
#sudo nano index.html     
Jeremy-Web02!   
save   
#Sudo systemctl restart httpd    

Edit firewall to allow http and ssh:   
#sudo firewall-cmd -permanent --add-port=80/tcp    
#sudo firewall-cmd -permanent --add-port=22/tcp   
#sudo firewall-cmd --reload   

**Pacemaker Configs:**  
#sudo yum install -y httpd  
#sudo nano /var/www/html/index.html   
Web02-jeremy!   
SAVE   

#sudo nano /etc/hosts   
10.0.5.100 NODE1  
10.0.5.101 NODE2   
SAVE  
       
#sudo yum install -y pacemaker pcs  
#sudo systemctl start pcsd.service  
#sudo systemctl enable pcsd.service   
#sudo passwd  hacluster (enter new password)     
#sudo pcs cluster auth NODE1 NODE2   

**************HA1 Configs:**************
Setup IP, gateway etc:
$sudo nano /etc/netplan/50-cloud-init.yaml  
/etc/netplan/50-cloud-init.yaml  
network:  
    ethernets:  
        ens160:   
            dhcp4: no   
            addresses: [10.0.6.11/24, ]   
            gateway4: 10.0.6.1  
            nameservers:   
                    addresses: [10.0.6.1, ]  
    version: 2   
   
SAVE   
$sudo netplan apply
 
Allow Pacemaker ports in Firewall:  
$sudo ufw enable  
$sudo ufw allow 2224  
$sudo ufw allow 3121  
$sudo ufw allow 21064  
$sudo ufw allow 5405  
$sudo ufw reload  



