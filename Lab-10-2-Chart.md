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


Step 2: Assign Ip Address on each Router port


Step 4: Configure Static Routes on routers 0, and 1, and RIP Routes to routers 2 and 3.

   
Step 5: Create to VLANS on Switch0 "Your First Name" and "Your Last Name". Assign port Fa0/1 to "Your First Name" adn prot Fa1/1 to "Your Last Name"
Step 6: At the end Test Machine shoudl be able to ping PCs 1, 2 and 3. SCreen capture command line ping of "Test Machine" pining PCs 1, 2, adn 3. 
Step 7: Screen Capture the VLAN database from Switch0