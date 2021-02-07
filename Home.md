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