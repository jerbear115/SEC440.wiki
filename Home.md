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
#set service dns forwarding listen-on eth1   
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
