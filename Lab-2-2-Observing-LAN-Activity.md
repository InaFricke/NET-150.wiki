## Objective: 

In this lab, students will observe traffic in a simple LAN

## Goals:

Understand the role of MAC addresses in LAN communication
Observe ARP communication
Introduce basic features of Wireshark and traffic analysis

## Commands Linux

use "ip route show" to locate the IP address
![image](https://user-images.githubusercontent.com/112408740/215131061-dd63befe-d7c2-43bc-8586-3ef1dbb4d14f.png)

ping (IP) works for linux

ping -c 4 (ip)  only run 4 times

ctrl c to escape from constant running

ping (link) do not include https

## What is a MAC address?

The MAC Address (Layer 2):
Networked devices have an electronic hardware interface to the LAN called a  Network Interface Card (NIC). The NIC contains the MAC (Media Access Control) address. 
These are hard coded and operate at OSI layer 2. Comparatively, IP addresses are at OSI layer 3. 
Consists of 6 bytes or 48 bits 
Displayed in 12 hexadecimal digits ex: 33:c4:d8:90:e2:fb
The first 6 hex codes are used to indicate the organizationally unique identifier (OUI)
MAC address is assigned by the manufacturer/vendor (permanent)

## How do you look up a mac address?

 "ipconfig /all" (Windows) or "ifconfig" (Mac) and press Enter.
It will be under  "Physical Address" or "MAC Address" 

## What is wireshark?

Wireshark is a network protocol analyzer/application that captures packets from a network connection, such as from your computer to your home office or the internet. Packet is the name given to a discrete unit of data in a typical Ethernet network. 

Open Wireshark and select the network interface you want to capture traffic on.

Start capturing packets by clicking the "Start" button in the toolbar.

Analyze the captured packets in real-time or stop the capture when you have captured enough packets to analyze.

You can apply filters to the captured packets to isolate specific traffic or search for specific network behavior.

Wireshark provides detailed information about each packet, including the source and destination IP addresses, port numbers, and protocol used.


## How to find a protocol

Type the protocol name in the display filter toolbar of the Wireshark window and press enter to apply the filter.
