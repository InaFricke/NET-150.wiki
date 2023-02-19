Objective: Understand broadcast domains on a layer 2 LAN

Goals:

Observe and explain the importance of ARP and layer 2 broadcasts
Understand the limitations of layer 2 LANs 
Introduce the need for "routing" to connect LANs
Observe the impact on layer 2 headers (MAC Addresses) as packets cross from one LAN to another

Tech Journal

ping 8.8.8.8
ICMP protocol is used
when using Linux use the command:

**ip addr**

to look up the computer's IP address

The search bar at the top of Wireshark is a great tool to filter.

analyzed network traffic between my workstation and my partners.  


**netstat** windows/ most systems   

TCP show open connections


## ARP

arp -a (using a command prompt) can display the history of MAC addresses stored on the computer in the arp cache (Think of cookies on a website). When using the command, check the last section. 


Check your arp cache
Local address or distant address (arp directly or arp the default gateway)
Sends a broadcast out to everybody because they are operating at layer 2
Destination MAC address is all FFFFFFFFF
Respond point to point back to you with their address 

## how to capture a packet and how to look through network traffic. 

Click on the "Capture" menu, then "Start" to begin capturing packets. You can choose to capture packets on a specific network interface or on all interfaces.

Generate network traffic (using ping or the internet)

Analyze captured packets: Once packets have been captured, you can start analyzing them using Wireshark's tools and filters. You can use the filter bar at the top of the screen to filter packets based on different criteria, such as protocol, source IP address, or destination port.

Interpret packet contents: Look at the packet details in the middle panel of the screen, showing the packet header and payload. You can expand each layer of the packet to view its contents in detail.
 

