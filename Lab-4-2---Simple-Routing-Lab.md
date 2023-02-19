Teach Journal:

## Define default gateway?

The default gateway is used to communicate with devices out side the LAN unless a specific path is given. The default gateway is assigned an IP address, which is typically the first usable IP address in the subnet.

## What is a subnet mask?

A subnet mask is a 32-bit binary number used to divide an IP address into network and host addresses
Exp. I have highlighted the portion of the subnet mask that represents the network. The unhighlighted section represents the host address. I believe with a subnet mask of  255.255.255.0, 254 host addresses can be used to assign IP addresses to devices on the network. Originally 256 but the first and last are used for the network and broadcast addresses.

IP address: 192.168.1.10
Subnet Mask: 255.255.255.0


## How do you set the ** gateway address** on a workstation in Packet Tracer?

To set the gateway for a PC, choose the Config tab, and then choose 'Settings' in the left-hand menu. You can enter the gateway IP in the 'Gateway' field (make sure the 'Static' button above it is selected). 

In most networks, the default gateway is assigned an IP address, which is typically the first usable IP address in the subnet.

How do you set the **IP and subnet mask** on **different interfaces** of a multilayer switch?

each port is a distinct interface, they all have to be given their own address.

Click on the multilayer switch, choose the Config tab in the window that appears, and then pick the FastEthernet interface that you want to configure (in the example below, we're selecting FastEthernet0/1).


Enter the  default gateway IPs on their interfaces exp :

FastEthernet0/1: 192.168.1.1
FastEthernet0/2: 192.168.2.1
FastEthernet0/3: 192.168.3.1
All subnet masks will be 255.255.255.0

 
Ping can be used to test the connectivity. 
Note that sometimes the first ping request between two machines will time out - this is just a relic of Packet Tracer, and subsequent pings should succeed.

How do you **enter simulation **mode in Packet Tracer?

Click on the Simulation button in the bottom-right corner of the Packet Tracer window.
![image](https://user-images.githubusercontent.com/112408740/218335403-ae732e01-65e0-4b74-b3ef-ff684585190d.png)

How do you set **which types of packets you want to see** in Simulation Mode?

A Simulation panel will appear on the right side of the window. Since Packet Tracer will simulate many protocols by default, click the 'Show All/None' button at the bottom of this window, and then click the 'Edit Filters' button. Check the ICMP box in the IPv4 tab of the window that pops up.

(I had to deselect everything else)

