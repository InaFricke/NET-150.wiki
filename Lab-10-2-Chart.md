Step 1: Assigned IP address and gatway address on Each PC. 

Router 0
default gateway and router IP

10.0.0.1 /8
PC IP
10.0.0.2 /8

***

Router 1
default gateway and router IP

30.0.0.1 /8
PC IP
30.0.0.2 /8

***


Router 2
default gateway and router IP

50.0.0.1 /8
PC IP
50.0.0.2 /8

***


Router 3
default gateway and router IP

70.0.0.1 /8
PC IP
70.0.0.2 /8

***


Router 4
default gateway and router IP

90.0.0.1 /8
PC IP
90.0.0.2 /8
PC IP
90.0.0.3 /8

***


<img width="700" alt="image" src="https://user-images.githubusercontent.com/112408740/229825723-20269012-88e3-4f0e-a211-dc2b1e972732.png">

I could not get the routers set up with static to talk to the routers setup with RIP.
In the future always look at what the commands would be for the stuff you are doing the in the gui.

RIP its all the networks touching it and with static it's everything accept the directly connected ports

