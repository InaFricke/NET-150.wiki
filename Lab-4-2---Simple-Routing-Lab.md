Teach Journal:

Define default gateway?

The default gateway is used to communicate with devices out side the LAN unless a specific path is given. The default gateway is assigned an IP address, which is typically the first usable IP address in the subnet.

What is a subnet mask?

A subnet mask is a 32-bit binary number used to divide an IP address into network and host addresses
Exp. I have highlighted the portion of the subnet mask that represents the network. The unhighlighted section represents the host address. I believe with a subnet mask of  255.255.255.0, 254 host addresses can be used to assign IP addresses to devices on the network. Originally 256 but the first and last are used for the network and broadcast addresses.
IP address: 192.168.1.10
Subnet Mask: 255.255.255.0


How do you set the** gateway address** on a workstation in Packet Tracer?

To set the gateway for a PC, choose the Config tab, and then choose 'Settings' in the left-hand menu. You can enter the gateway IP in the 'Gateway' field (make sure the 'Static' button above it is selected). 

In most networks, the default gateway is assigned an IP address, which is typically the first usable IP address in the subnet.

How do you set the **IP and subnet mask** on **different interfaces** of a multilayer switch?

each port is a distinct interface, they all have to be given their own address.

Click on the multilayer switch, choose the Config tab in the window that appears, and then pick the FastEthernet interface that you want to configure (in the example below, we're selecting FastEthernet0/1).

lab41-PT-3.PNG

6. Enter the following IPs on these interfaces:

FastEthernet0/1: 192.168.1.1
FastEthernet0/2: 192.168.2.1
FastEthernet0/3: 192.168.3.1
All subnet masks will be 255.255.255.0
How do you **enter simulation **mode in Packet Tracer?

How do you set **which types of packets you want to see** in Simulation Mode?