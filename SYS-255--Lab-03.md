In this lab, we set up our dhcp01 workstations. To start off setting this up, we must set up the networks. We power on the workstation, and once we're in the workstation, we use the command "nmtui." This will show us a small and new menu, and we have to our arrow keys to navigate through the menu. From the menu, we navigate to the network settings, and we set the IPv4 settings from automatic to manual. Then, we manually enter in the IP, DNS, Gateway, and the Domain. 
The IP will be, 10.0.5.3/24, the gateway will be, 10.0.5.2, the DNS will be, 10.0.5.5, and the domain is yourname.local. After, we'ev changed those settings, we change the host name to, dhcp01-yourname. 
After, we need to add privileged users. You type "useradd name" and then "passwd name." Then, you type "usermod -aG wheel name." To make sure everything was done correctly, we should be able to ping systems inside 10.0.5.0/24 as well as outside our network. 

3 Linux Commands:

dd: this command copies and converts files into the appropriate format

netstat: this command shows your network statistics, as well as information on how your system/computer is communicating with other devices

rmdir: this command is quite simple, it just removes the chosen or selected directories. 
