Welcome to the tech-journal-NET-150 wiki!

Lab 1-1 Network Connectivity Testing: in this lab we worked on looking at various network diagnostic tools like ipcofnig, ping, etc.
Record the following for the ipconfig, ping, tracert, and nslookup commands:

What information does each command provide?
ipconfig: general network interface information like your IP address and MAC for your network card. 
tracert: used for measuring delays in packet delivery between two network destinations. 
nslookup: tool that provides DNS records for a domain

How do you use each one?
ipconfig or ipconfig /all
tracert [destination IP goes here]
nslookup [domain]

Document how you open a command prompt on Windows.
windows search 'cmd' and open or run as admin depending on task.


Lab 2-1 Packet Tracer Intro: In this lab we set up a virtual network using the packet tracer application.

How do you deploy workstations and switches in Packet Tracer?
you go to the network devices tab in the bottom left and then drag and drop the desired device into the workspace.

How do connect these devices with cables?
you go to the cables icon in the bottom left and then drag and drop the desired cable to the desired machine and go through the prompts. 

How do you access the command-line terminal on a Packet Tracer PC?
you click the PC you want and go to the desktop panel at the top and select command prompt. 

Lab 2-2 Observing LAN Activity: In this lab we used Wireshark to inspect the network traffic of pings that we sent out to ourselves and a mystery IP. 

How did you find the Ethernet interface to use for Wireshark?
There is a connectivity line for each interface and the correct interface will have a weird graph compared to the others which will look very constant or low depending on what's going on with your other network interfaces. 

Did you use any filters to find your ping packets?
yes I used the imp filter to look for my ping packets. 

Where did you find the MAC addresses within the network packets?
I found the MAC addresses in the destination and source network headers when observing a ping packet. 
A brief summary for each lab (1 Point)
Lab 5-1 IP/Subnet Mask Exercises: This was an exercise in identifying host and network IDs as well as some basic subnet info. 
How do you convert a single octet within an IP address from decimal to binary?
first you take the part after the dot and then create 8 0s as each octet is 8 binary digits or bits and then use binary we learned to represent octet in binary. 
How do you find the network and host ID within an IP address?
you find out the class and then look for usually the first 3 octets, as they are usually the network ID and the final octet is usually the host ID represented as 0.0.0.X
How do you create a subnet ID within an IP address?
find out how many bits are needed to represent however many subnets are necessary and then reserve those for use as subnet ID. 

Lab 5-2 Subnetting Charts (4 Points): This was an exercise in finding subnet masks, IDs, and available host ranges for a subnet. 
What steps would you take to subnet a network? the first step would be to find out how many subnets are needed, then find out how many bits you need to reserve from host ID, then determine what the broadcast addresses will be as well as subnet address, and then finally determine host range. 
Given a subnet network address, how would you determine...
The broadcast address?
take all bits after subnet ID and flip to one
The range of usable IP addresses?
you exclude the broadcast and subnet addresses and then keep going until you hit the subnet address for the next subnet and then repeat process from there. 
Lab 6-1 Simple Subnet Design (1 Point) This was a lab about putting the parts together to create 4 subnets and determine subnet addresses, broadcast addresses, subnet masks, etc.  
If you must support X equal-sized subnets, how many bits do you need in your subnet ID?
1 bit is 2 subnets so you need X/2 subnets and for the case where X is an odd number increase X by 1 and the answer will be the same 

Lab 6-2 Subnetting in Packet Tracer (1 Point) this lab we created the subnet from the previous lab in packet tracer using provided startup file. 
Nothing in particular, but be sure to include the standard entry information (brief summary of lab, any troubleshooting steps you took, etc.).