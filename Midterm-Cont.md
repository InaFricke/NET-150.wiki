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