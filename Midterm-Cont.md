# Topology
Star Topology The most common networking topology in today’s LANs, in which all networking devices connect to a central switch or hub.
 
Bus Topology A network topology in which the computers share the media (coaxial cable) for data transmission

Mesh Topology A network topology in which all networking devices are directly connected to each other

Token Ring Topology A network topology configured in a logical ring that complements the token-passing protocol

![](https://assets-global.website-files.com/620d42e86cb8ec4d0839e59d/6230eed9d9792f3709c5ffd6_5f1086baa37c842a30184650_network-topology-types-diagram.png)

# Private IP


![](http://www.homenethowto.com/wp-content/uploads/table-private-ip-addr.png)

![](https://i0.wp.com/ipwithease.com/wp-content/uploads/2018/07/img_5b5f52b5ec2f1.png?resize=708%2C401&ssl=1)

# Physical address

ipconfig/all
traert

# OSI

![](https://media.fs.com/images/community/upload/kindEditor/202107/29/original-seven-layers-of-osi-model-1627523878-JYjV8oybcC.png)

![](http://www.blackmoreops.com/wp-content/uploads/2016/05/OSI-Layer-Please-Do-Not-Tell-Secret-Passwords-Anytime-blackMORE-Ops-1.png)

1. [Physical layer](https://learning.oreilly.com/library/view/networking-essentials-a/9780134866116/glossary.xhtml#glo_418): 
Provides the electrical and mechanical connection to the network. 
technologies working in this layer are
 Electronic Industries Alliance/Telecommunications Industry Association (EIA/TIA)–related technologies, UTP, fiber, and network interface cards (NICs).
2. [Data link layer](https://learning.oreilly.com/library/view/networking-essentials-a/9780134866116/glossary.xhtml#glo_119): Handles error recovery, flow control (synchronization), and sequencing (which terminals are sending and which are receiving). It is considered the “media access control layer” and is where media access control (MAC) addressing is defined. The Ethernet 802.3 standard is defined in this area, which is why the MAC address is sometimes called the Ethernet address.
3. [Network layer](https://learning.oreilly.com/library/view/networking-essentials-a/9780134866116/glossary.xhtml#glo_370): Accepts outgoing messages and combines messages or segments into packets, adding a header that includes routing information. It acts as the network controller. Examples of protocols working in this layer are Internet Protocol (IP) and Internetwork Packet Exchange (IPX).
4. [Transport layer](https://learning.oreilly.com/library/view/networking-essentials-a/9780134866116/glossary.xhtml#glo_585): Is concerned with message integrity between source and destination. It also segments/reassembles (the packets) and handles flow control. Examples of protocols working in this layer are Transmission Control Protocol (TCP) and User Datagram Protocol (UDP).
5. [Session layer](https://learning.oreilly.com/library/view/networking-essentials-a/9780134866116/glossary.xhtml#glo_493): Provides the control functions necessary to establish, manage, and terminate the connections as required to satisfy the user request. Examples of technologies working in this layer are Network File System (NFS) and Structured Query Language (SQL).
6. [Presentation layer](https://learning.oreilly.com/library/view/networking-essentials-a/9780134866116/glossary.xhtml#glo_434): Accepts and structures the messages for the application. It translates the message from one code to another, if necessary. This layer is responsible for data compression and encryption. Examples of technologies working in this layer are American Standard Code for Information Interchange (ASCII) and Joint Photographic Experts Group (JPEG).
7. [Application layer](https://learning.oreilly.com/library/view/networking-essentials-a/9780134866116/glossary.xhtml#glo_28): Interacts with application programs that incorporate a communication component such as your Internet browser and email. This layer is responsible for logging the message in, interpreting the request, and determining what information is needed to support the request. Examples are Hypertext Transfer Protocol (HTTP) for web browsing, File Transfer Protocol (FTP) for transferring files, and Simple Mail Transfer Protocol (SMTP) for email transmission.

# Routers

Routers **operate at layer 3**, the network layer, of the OSI model. At this layer, routers use **IP addresses** to route packets between different networks.

(When a router receives a packet, it looks at the destination IP address in the packet header and uses its routing table to determine the best path for the packet to reach its destination. The router then forwards the packet to the next hop in the path.
Routers may also perform other functions such as network address translation (NAT) and access control lists (ACLs) to control the flow of traffic.)

# Switch 

A switch operates at **layer 2**, the data link layer, of the OSI model. At this layer, switches use **MAC addresses** to forward frames between devices on the same network.

(When a switch receives a frame, it looks at the destination MAC address in the frame header and uses its MAC address table to determine the best port to forward the frame to. The switch then forwards the frame only to the port where the destination device is located, rather than broadcasting it to all ports like a hub would.

Switches build their MAC address table dynamically through a process called "learning." When a switch receives a frame from a device on a port, it associates the source MAC address of the frame with that port in its MAC address table. This way, the switch can quickly look up the destination MAC address of a frame in its table and forward it to the correct port.

Switches may also perform other functions such as VLAN tagging and Quality of Service (QoS) to prioritize network traffic.)

# Broadcast addresses

Layer 2: there is a special broadcast MAC address that is used in Layer 2 networks, which is called the "broadcast MAC address" or the "MAC broadcast address." The broadcast MAC address is represented by a string of hexadecimal digits, where all bits are set to 1, which is FF:FF:FF:FF:FF:FF in the standard notation.

When a device sends a frame with the destination MAC address set to the broadcast MAC address, it is delivered to all devices on the same network segment. This is called a "broadcast frame," and it is used for network discovery, DHCP requests, and other network management tasks.

# Switch

A [layer 2 switch](https://learning.oreilly.com/library/view/networking-essentials-a/9780134866116/glossary.xhtml#glo_291) is an improved network technology that addresses the issues of providing direct data connections, minimizing data collisions, and maximizing the use of a LAN’s bandwidth
improves the efficiency of the data transfer in the network. 
It operates at layer 2 of the OSI model and therefore uses the MAC or Ethernet address for making decisions related to forwarding data packets. 
The switch monitors data traffic on its ports and collects MAC address information in the same way a bridge does to build a table of MAC addresses for the devices connected to its ports. 
Much like a hub, a switch has multiple ports; much like a bridge, a switch can switch in a data connection from any port to any other port (and, therefore, a switch is sometimes called a [multiport bridge](https://learning.oreilly.com/library/view/networking-essentials-a/9780134866116/glossary.xhtml#glo_352)). 
A switch minimizes traffic congestion and isolates data traffic in the LAN.

# Switch vs hub

In a network with a switch and computers, when a broadcast frame is sent, it is delivered to all devices connected to the switch, regardless of whether they are the intended recipients of the message or not. This includes all computers, printers, servers, and any other devices connected to the switch.

However, in a network with a hub, when a broadcast frame is sent, it is delivered to all devices connected to the hub, including the original sender of the broadcast frame. This can cause unnecessary traffic on the network, as each device connected to the hub will process the broadcast frame, even if it is not the intended recipient of the message

# Network address from IP

![](https://www.tutorialspoint.com/ipv4/images/class_a_subnets.jpg)

153.104.21.10 /23

To find the network address for the IP address 153.104.21.10 /23, we need to perform a bitwise AND operation between the IP address and the subnet mask.

The subnet mask for /23 subnet is 255.255.254.0 in dotted decimal notation, or 11111111.11111111.11111110.00000000 in binary.

Converting the IP address to binary gives:

153.104.21.10 = 10011001.01101000.00010101.00001010

Performing a bitwise AND operation between the IP address and the subnet mask gives:

10011001.01101000.00010100.00000000

Converting this binary result back to decimal gives the network address of 153.104.20.0.

Therefore, the network address for the IP address 153.104.21.10 /23 is 153.104.20.0.

# ___ is a protocol used by systems to determine the MAC address of another system on the same network (ARP)


The protocol used by systems to determine the MAC address of another system on the same network is Address Resolution Protocol (ARP). 

ARP is used to map a known IP address to a MAC address.

When a device needs to communicate with another device on the same network, it first checks its ARP cache to see if it already has the MAC address of the destination device. 

If it doesn't have the MAC address, it sends an ARP broadcast message to all devices on the network asking for the MAC address of the device with the specific IP address. 

The device with the matching IP address responds with its MAC address, allowing the requesting device to complete the communication.

# Cider
![image](https://user-images.githubusercontent.com/112408740/224328232-17354428-c887-4cab-a125-f69c5f3358c6.png)

# the network interface

operates at layer 2

# Valid Mac addresses

Networked devices have an electronic hardware interface to the LAN called a  Network Interface Card (NIC). The NIC contains the MAC (Media Access Control) address. 
These are hard coded and operate at OSI layer 2. Comparatively, IP addresses are at OSI layer 3. 
Consists of 6 bytes or 48 bits 
Displayed in 12 hexadecimal digits ex: 33:c4:d8:90:e2:fb
The first 6 hex codes are used to indicate the organizationally unique identifier (OUI)
MAC address is assigned by the manufacturer/vendor 

A valid [MAC address](https://www.geeksforgeeks.org/introduction-of-mac-address-in-computer-network/) must satisfy the following conditions: 

It must contain 12 hexadecimal digits.
One way to represent them is to form six pairs of the characters separated with a hyphen (-) or colon(:). For example, 01-23-45-67-89-AB is a valid MAC address.
Another way to represent them is to form three groups of four hexadecimal digits separated by dots(.). For example, 0123.4567.89AB is a valid MAC address.

IPv4
![](https://study.com/cimages/multimages/16/512px-ipv4_address.svg.png)

Subnet Mask (True or False Q) (probs false because subnets are 32bit, not 48)

The Block ID is the first six characters of a MAC address. 

# Conectivity

ping

tracert