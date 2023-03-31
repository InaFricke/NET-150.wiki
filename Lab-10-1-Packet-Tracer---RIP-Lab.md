# Packet Tracer Class Lab - Understanding RIP
This Packet Tracer lab has been provided to help you gain a better understanding of how to configure and troubleshoot RIP version 2 in this lab we will configure a basic lab topology, enable RIPv2 on the routers and configure them to advertise their networks.

## Learning Objectives:

Review basic router and switch configuration.
Enable RIPv2 on a router.
Advertise networks using RIPv2.
Observe and inspect RIPv2 Packets
 

The Routing Information Protocol (RIP) is one of the oldest distance-vector routing protocols, which uses the hop count as a routing metric. RIP avoids routing loops by employing a limit on the number of hops permitted in a path from the source to a destination. The maximum number of hops permitted for RIP is 15. A hop count of 16 is considered an infinite distance, in other words the route is considered unreachable. Despite this limitation, RIP works great for basic route communications between devices.

## Here are some important RIP facts:

Cisco routers don't enable RIPv2 by default. To use RIPv2, you must use the ver 2 command in RIP Router Configuration Mode.
RIP uses hop count as it’s metric.
How RIP works
With RIP, a router sends its full routing table to all other connected routers every 30 seconds. Triggered updates can also occur if a router goes down before the 30-second timer has expired.

RIP performs "routing by rumor" and is more prone to loops than other routing protocols. That's because a RIP router sends its entire routing table to every other router. All other routers do the same, and because there's no real neighbor relationship or calculation of routes, the routers have little firsthand knowledge of available networks.


1. configure the network using RIP

This means that the routers will learn about neighboring routers and network through RIP Broadcasts
Configuring RIP involves 
- Enabling it on the router
- declaring which of the directly connected networks should be advertised

Commands:

**Router rip**

**version 2**

![image](https://user-images.githubusercontent.com/112408740/228283233-3da25d94-35bd-4001-8419-adca7078fb46.png)

<img width="381" alt="image" src="https://user-images.githubusercontent.com/112408740/228284737-38f489a9-6e83-49bf-a3b9-7a63f53110cf.png">

**ROUTER 2**

192.168.30.0

10.10.20.0


**ROUTER 3**

192.168.10.0

10.10.10.0

**ROUTER 1**

192.168.20.0

10.10.10.0

10.10.20.0

Successful ping to all computers

Go to R2, exit "config" mode, and type "show ip route".  You should see all of the networks in the table.

![image](https://user-images.githubusercontent.com/112408740/228310673-a63bcf77-729b-400b-a68e-61fb72d6b340.png)

## Issues
My simulation mode is showing things besides RIP I have checked all connections and is unsure of the issue. I have filtered it so it should only show rip but it will not apear.

selecting show all/none cleared the filters and I could choose rip. Make sure to close completely before attempting to view traffic.

Add an entry for configuring RIPv2 on Cisco
Include any troubleshooting steps you had to take