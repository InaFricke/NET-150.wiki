### Router

A router is a networking device that connects multiple devices together and routes data packets between them. Its primary role is to forward data packets between different networks, such as between a home network and the internet.

Routers use routing tables to determine the best path for forwarding data packets to their destination. They also perform network address translation (NAT), which allows multiple devices on a private network to share a single public IP address.

In addition to routing data, routers can also provide additional features such as firewall protection, virtual private network (VPN) connectivity, and Quality of Service (QoS) controls to prioritize traffic.

Overall, routers play a critical role in connecting devices together and enabling communication between them over the internet, making them an essential component of modern network infrastructure.

### Switch

A switch is a networking device that connects multiple devices together in a local area network (LAN) and facilitates communication between them. Its primary role is to forward data packets between devices on the same network.

Switches use MAC addresses to identify devices on the network and forward data packets to the appropriate destination. They create a dedicated connection between the source and destination devices and do not broadcast data packets to all devices on the network, unlike hubs.

Switches can also provide additional features such as VLANs (virtual local area networks), which allow networks to be divided into separate logical segments for security and management purposes.

Overall, switches play a critical role in local area networks by improving network performance, increasing network security, and providing flexibility in network design and management.

### Broadcast domain
A broadcast domain is a domain in which a broadcast is forwarded. A broadcast domain contains all devices that can reach each other at the data link layer (OSI layer 2) by using broadcast.

A broadcast domain is a logical division of a computer network, in which all devices can receive broadcast messages from each other. Broadcast messages are packets sent to every device on the network, and they are typically used for things like network discovery, address resolution, and other network management tasks.

In a broadcast domain, all devices are connected to the same Layer 2 network segment and share the same broadcast domain address. This means that broadcast packets sent by any device will be received by every other device in the same broadcast domain.

The size of a broadcast domain can vary depending on the network topology and configuration. For example, a broadcast domain could be limited to a single LAN (local area network), or it could span multiple interconnected LANs. The larger the broadcast domain, the more broadcast traffic is generated, which can lead to increased network congestion and decreased performance.

Broadcast domains can be segmented using routers or Layer 3 switches, which can create smaller broadcast domains by blocking broadcast traffic between different network segments. This can help reduce network congestion and improve overall network performance.

### Default gateway
A default gateway is a network device or address that serves as an entry point to a network or the internet. It is typically the IP address of the router that connects a local network to the internet.

When a device on a network needs to communicate with a device on another network or the internet, it sends the data packets to the default gateway, which forwards them to the appropriate destination. The default gateway acts as an intermediary between the local network and external networks, providing a point of access to the internet and other remote networks.

Every device on a network must be configured with a default gateway in order to access resources outside of the local network. The default gateway is usually set up during the network configuration process and can be changed if necessary.

Without a default gateway, devices on a network are unable to communicate with devices outside of the local network, effectively isolating the network from the rest of the internet.

### Arp

ARP stands for Address Resolution Protocol. It is a network protocol used to resolve or map a network address (such as an IP address) to a physical address (such as a MAC address).

When a device on a network wants to communicate with another device, it needs to know the physical address of the device it is trying to reach. However, devices typically use network addresses (such as IP addresses) to identify each other. This is where ARP comes in.

ARP works by broadcasting a message to all devices on the network, asking the device with the corresponding IP address to respond with its physical address (MAC address). Once the ARP request is received, the device with the corresponding IP address will respond with its MAC address, which can then be used to establish a connection between the two devices.

ARP caches the results of previous address resolutions to speed up the process in the future. The cache is called the ARP cache, and it stores the mapping between IP addresses and MAC addresses for devices on the network.

ARP operates at Layer 2, the Data Link layer, of the OSI (Open Systems Interconnection) model, and is an essential part of the process of sending data packets between devices on a network.

### IPv4 addresses are associated with Layer 3, the Network layer, of the OSI (Open Systems Interconnection) model. This layer is responsible for logical addressing, routing, and forwarding of data packets between networks.

IPv4 addresses are 32-bit numerical addresses used to identify devices on a network. They are used to route data packets across multiple networks, and are an essential component of internet communication.

Devices on a network use their IP addresses to communicate with other devices on the same network or on other networks, and the Network layer is responsible for determining the best path for data packets to travel between these devices.

Overall, IPv4 addresses are an integral part of the Network layer of the OSI model, and are critical for the operation of the internet and other computer networks.




7. Application Layer

The application layer is used by end-user software such as web browsers and email clients. It provides protocols that allow software to send and receive information and present meaningful data to users. A few examples of application layer protocols are the [Hypertext Transfer Protocol](https://www.imperva.com/learn/performance/http2/) (HTTP), File Transfer Protocol (FTP), Post Office Protocol (POP), Simple Mail Transfer Protocol (SMTP), and Domain Name System (DNS).

6. Presentation Layer

The presentation layer prepares data for the application layer. It defines how two devices should encode, encrypt, and compress data so it is received correctly on the other end. The presentation layer takes any data transmitted by the application layer and prepares it for transmission over the session layer.

5. Session Layer

The session layer creates communication channels, called sessions, between devices. It is responsible for opening sessions, ensuring they remain open and functional while data is being transferred, and closing them when communication ends. The session layer can also set checkpoints during a data transfer—if the session is interrupted, devices can resume data transfer from the last checkpoint.

4. Transport Layer

The transport layer takes data transferred in the session layer and breaks it into “segments” on the transmitting end. It is responsible for reassembling the segments on the receiving end, turning it back into data that can be used by the session layer. The transport layer carries out flow control, sending data at a rate that matches the connection speed of the receiving device, and error control, checking if data was received incorrectly and if not, requesting it again.

3. Network Layer

The network layer has two main functions. One is breaking up segments into network packets, and reassembling the packets on the receiving end. The other is routing packets by discovering the best path across a physical network. The network layer uses network addresses (typically Internet Protocol addresses) to route packets to a destination node.

2. Data Link Layer

The data link layer establishes and terminates a connection between two physically-connected nodes on a network. It breaks up packets into frames and sends them from source to destination. This layer is composed of two parts—Logical Link Control (LLC), which identifies network protocols, performs error checking and synchronizes frames, and Media Access Control (MAC) which uses MAC addresses to connect devices and define permissions to transmit and receive data.

1. Physical Layer

The physical layer is responsible for the physical cable or wireless connection between network nodes. It defines the connector, the electrical cable or wireless technology connecting the devices, and is responsible for transmission of the raw data, which is simply a series of 0s and 1s, while taking care of bit rate control.

### Subnetting

Subnetting is the process of dividing a larger network into smaller subnetworks or subnets. This can improve network performance, security, and management.

To subnet a network, you need to select an appropriate subnet mask. The subnet mask is a 32-bit binary number that is used to divide an IP address into the network and host portions. The bits in the subnet mask that are set to 1 represent the network portion, while the bits set to 0 represent the host portion.

For example, if you have an IP address of 192.168.0.1 with a subnet mask of 255.255.255.0, the first 24 bits of the IP address (192.168.0) represent the network portion, while the last 8 bits (1) represent the host portion.

To identify the network address, you simply need to set all of the bits in the host portion to 0. In the example above, the network address would be 192.168.0.0.

To identify the broadcast address, you need to set all of the bits in the host portion to 1. In the example above, the broadcast address would be 192.168.0.255.

To identify the usable host ranges in a subnet, you need to exclude the network address and the broadcast address from the available range of IP addresses. For example, if you have a subnet with a network address of 192.168.0.0 and a broadcast address of 192.168.0.255, the usable host range would be from 192.168.0.1 to 192.168.0.254. This range includes 254 IP addresses that can be assigned to devices on the subnet.

### Private IP addressing

10.0.0.0 - 10.255.255.255 (10/8 prefix)
172.16.0.0 - 172.31.255.255 (172.16/12 prefix)
192.168.0.0 - 192.168.255.255 (192.168/16 prefix)



