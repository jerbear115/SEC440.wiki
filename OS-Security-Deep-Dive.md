### Parrot Security OS v4.8 
![](https://itigic.com/wp-content/uploads/2020/03/parrot-os-linux.jpg)

Parrot Security is a Debian based OS that uses a Linux 5.5 Kernel. First starting in 2013, it slowly became a favorable choice for pentesters, vulnerability assessment/mitigations, forensics and even anonymous web browsing over the years. The current versions come packed with various tools for these tasks, similar to the Kali Linux suite. For the purposes of this assignment, we are going to look at the OS tool included called AnonSurf.

## AnonSurf
This is a utility included in the Security versions of Parrot OS, and what it does is force all operating system communications route over the TOR network. Rather than only having a web browser capable of onion routing, this tool wraps the entire OS into a TOR exclusive communication, meaning that everything on this system including communication protocols are anonymized including your IP. 
![](https://www.ceos3c.com/wp-content/uploads/2018/02/2018-02-07-15_07_32.png)

## Build Notes
Navigate here to download the OS ISO: https://download.parrot.sh/parrot/iso/4.8/
*Choose Parrot-security-4.8_x64.iso* 

We are going to use VMware to run this OS  
Select create new virtual machine 
Select choose ISO to run from and select the once download previously 
Set the OS to Linux and choose Debian 9.x x64 
Defaults for everything else and create and boot up the vm. 

Select boot in "Live Mode", Installation process does not need to be used  right now. 

Once booted up, we can then proceed to find and use our security tool to anonymize ourself. 


>sudo anonsurf start  
* Here you can see its starting, it clears out DNS chache, Resolver cache, and closes all applications running like browsers that may have open cookies assigned to your regular IP. 
 
*Entire system is wrapped within a Tor  node, not just the web browser. So lets check our location and new IP it gave us to see that it works.  


