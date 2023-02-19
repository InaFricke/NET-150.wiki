Objective: Observe Address Resolution Protocol operations and draw conclusions on how Layer 2 (MAC) and Layer 3 (IP) addresses interoperate.

Goals:

Understand how ARP is used between hosts on a LAN
Recognize the basic flow of ARP
Identify the role of broadcasts with ARP


Tech Journal

## Make sure to document among other things, how to dump your arp cache in linux 
Clear the arp cache command “arp -d”
I used: netsh interface ip delete arpcache
![image](https://user-images.githubusercontent.com/112408740/216652498-71373dd5-112c-4415-93e0-6a0ff4f9d5f1.png)

note the default gateway by using ipconfig  
Default Gateway: 192.168.3.250

Open Wireshark and start a capture.
netsh interface ip delete arpcache
ping 192.168.3.250
Stop Capture




