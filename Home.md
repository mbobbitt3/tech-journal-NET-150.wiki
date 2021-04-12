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

Lab 3-1 ARP Observation (3 Points) in this lab we looked at how to view and clear ARP cache, as well as how to observe ARP traffic in Wireshark. \
How to open an Admin Command Prompt
you right click the cmd icon in Windows and select run as administrator \
How to clear the ARP cache?
open an elevated command prompt and type arp -d. \
How you can filter a packet capture in Wireshark to view just ARP packets
you would select the ARP filter in Wireshark \

Lab 3-2 Observing ARP In Packet Tracer (3 Points) in this lab we set up a LAN and observed how ARP works among different machines in packet tracer.  \
How do you assign IP addresses and subnet masks to PCs in Packet Tracer?
you click on the PC and go to config, and enter an IP address and correct subnet mask. 
How do you enter admin mode on the CLI in Packet Tracer?
you open a command prompt for the desired machine and then type enable in the prompt \
How can you view the MAC address table from the CLI in Packet Tracer?
go into a elevated command prompt and type show mac-address-table \

Lab 4-1 Simple Routing Lab (4 Points) in this lab we looked at how packets travel throughout a network in packet tracer.  \
How do you set the gateway address on a workstation in Packet Tracer?
go into config and in the global settings tab there is an option to enter a default gateway address for the desired workstation. \
How do you set the IP and subnet mask on different interfaces of a multilayer switch?
you go into the config settings and select the desired interface, then enter the desired IP and subnet mask. \
How do you enter simulation mode in Packet Tracer?
in the bottom right there is a tab called simulation mode that you click and then you can pause play or step to simulate different protocols. \
How do you set which types of packets you want to see in Simulation Mode?
In the edit filters tab of simulation mode this will bring up a tab that will allow you to select which types of packets you want to see. \

Lab 5-1 IP/Subnet Mask Exercises: This was an exercise in identifying host and network IDs as well as some basic subnet info. 
How do you convert a single octet within an IP address from decimal to binary?
first you take the part after the dot and then create 8 0s as each octet is 8 binary digits or bits and then use binary we learned to represent octet in binary. 
How do you find the network and host ID within an IP address?
you find out the class and then look for usually the first 3 octets, as they are usually the network ID and the final octet is usually the host ID represented as 0.0.0.X
How do you create a subnet ID within an IP address?
find out how many bits are needed to represent however many subnets are necessary and then reserve those for use as subnet ID. 

Lab 5-2 Subnetting Charts (4 Points): This was an exercise in finding subnet masks, IDs, and available host ranges for a subnet. 
What steps would you take to subnet a network? 
The first step would be to find out how many subnets are needed, then find out how many bits you need to reserve from host ID, then determine what the broadcast addresses will be as well as subnet address, and then finally determine host range. 
Given a subnet network address, how would you determine...
The broadcast address?
take all bits after subnet ID and flip to one
The range of usable IP addresses?
you exclude the broadcast and subnet addresses and then keep going until you hit the subnet address for the next subnet and then repeat process from there. 

Lab 6-1 Simple Subnet Design: This was a lab about putting the parts together to create 4 subnets and determine subnet addresses, broadcast addresses, subnet masks, etc.  
If you must support X equal-sized subnets, how many bits do you need in your subnet ID?
1 bit is 2 subnets so you need X/2 subnets and for the case where X is an odd number increase X by 1 and the answer is how many bits are needed. 

Lab 6-2 Subnetting in Packet Tracer: this lab we created the subnet from the previous lab in packet tracer using provided startup file. 
Nothing in particular, but be sure to include the standard entry information (brief summary of lab, any troubleshooting steps you took, etc.). \

Lab 7-1 Tracing Routes: in this lab we used different tracert applications to analyze how pings differ based on distance traveled to various different routers. \


Lab 9-1 Packet Tracer: Static Routing (3 Points): In this lab we used Packet Tracer to configure routes using the ip route command to communicate between different networks. \
Standard entry information (brief summary of lab, any troubleshooting steps you took, etc.).
Answers to the following questions:
How do you enter "config mode" from the command-line interface of a router? \
You got to the CLI panel for the router and type "enable". \ 
How do you enter a static route through the command-line interface (i.e., what command do you use, and what information does the command include?) \ 
ip route (dest network add) (subnet mask) (next hop). \

Lab 9-2 Packet Tracer Static Routing, Part II (2 Points) this lab we looked at implementing static routing into a network we built ourselves in packet tracer. \
When a router receives a packet, what steps does it go through to decide where to send the packet to next? \
Check to the subnet mask to see if it is on the same network, send to next hop on the router to the correct network address until it reaches the correct one.  \

Lab 10-1 Packet Tracer RIP (5 Points) In this lab we used packet tracer to  configure RIPv2 routing among a LAN. 


Answers to the following questions:


How do you enable RIPv2 on a router?

you enter the config terminal for RIP routing and then type version 2. 


What networks should a RIP-enabled router advertise?

whatever networks it's been told to through routing.


What command do you use to advertise a network?

you would use the "network (network address to advertise)" 


How do you view the PDU details of a packet in Simulation Mode?
you would find a packet in the event list and then go to the packet details in the colored info header, then click the display PDU tab. 


Lab 10-2 RIP Routing Packet Tracer 2 (2 Points) In this lab we further configured a LAN to use RIPv2 networking to get multiple subnets talking to each other using RIP routing. 


How do you view the routes in a router's routing table?
you go to the CLI tab for a router and type "show ip route"


Lab 11-1 VLANs in Packet Tracer Part 1 (4 Points) In this lab we used Packet Tracer to set up a network of multiple VLANs so that each computer could ping it's associated machines in a particular VLAN. 


How do you create a VLAN on a switch?
You go to the switch config and then select the VLAN database tab and then add and remove VLANs as needed. 


How do you configure an access port on a switch?
in the config tab of the switch there is a option for each interface to be used as an access or trunk port and this is used to assign certain VLANs their own ports. 


How do you configure a trunk port on a switch?
The same as a access port, but instead after the trunk port is selected a range now needs to be selected that includes all the VLANs we have set up. 


Lab 11-2 VLANs in Packet Tracer Part II (2 Points) In this lab we added a connection from the router to the switches so each PC accross all the VLANs from last lab can talk to each other. 


What is required for devices on different VLANs to ping each other?
Routing is required for them to be able to ping each other. 