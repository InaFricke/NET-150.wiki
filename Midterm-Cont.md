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

![](data:image/jpeg;base64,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)
