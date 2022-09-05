This was our very first lab of the class. In this lab, we needed to set up and configure our own workstations and firewall. To do this, we needed to first navigate to vsphere, and once we got to vsphere, we went to fw01-sys255-02-name. Once we got there, we navigated to the firewalls settings and made sure that network adapters were set to WAN and LAN-name. Once that was done, we powered on our VM, and our next step was to assign the interfaces. To do this, from the menu, we type in "1" to reassign the network interface. We change the WAN interface name to emo and then we change the LAN interface name should to em1. After that, we were prompted for an optional interface and which case we just hit enter to pass it. Our next step was to set the interfaces IP addresses. For this, we type in "2" to configure these IPs. After that, we select 1 again to pick WAN, and following this is just Yes or No questions. We type "n" for using DHCP for the WAN IPv4 address, "y" for using a 24 bit subnet mask, we type in our gateway 10.0.17.2, 
Use the gateway as your IPv4 name server as well
We will not be using IPv6, respond no when asked about DHCP.
Press <ENTER> to bypass IPv6 configuration
When asked about HTTP for the GUI, respond no


