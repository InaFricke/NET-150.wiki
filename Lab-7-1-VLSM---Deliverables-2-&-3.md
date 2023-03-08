# Lab 7.1

### Create a chart/ plan

<img width="977" alt="image" src="https://user-images.githubusercontent.com/112408740/223815621-0a9a70ee-bec1-41d7-8618-2566ed16afab.png">

### RIP

it is important that the RIP protocol be set to RIP Version 2 before adding 172.16.0.0 as the network. 

There may be other ways of doing this, but here is how I did it. 

On each router, click the config tab and then RIP. This will put the router in configuration mode, enable privileges, and run the command "router rip"
Click on the CLI tab, click into the command line window and at the bottom prompt type "version 2" and press enter. 
Go back to the config tab and add your network.
It is important to do this as RIPv1 only handles /8, /16 and /24 networks. It does not work with classless subnets used by VLSM.


### Router error

issue: I had trouble connecting 3-gigabit ethernet ports to one router. They show up in the configuration but not when I am actively trying to connect them. I am not sure where the 3rd is going

1-Turn off the router

2-Select one of the two modules and drag it to the G0/0/2 interface (indicated by an arrow):
![image](https://user-images.githubusercontent.com/112408740/223789625-6d138fd9-9bef-4b1a-96d5-336b98454b67.png)

3-Turn on the router and you can occupy that interface

# process

1. 

Setup Gigabit ethernet ports by drag and drop

2. 

set up serial

3. 

Setup Rip table

<img width="552" alt="image" src="https://user-images.githubusercontent.com/112408740/223792240-d464bff8-1354-48b2-95d3-3d3caa088b37.png">

### Save as much as possible!!!! (whole lab deleted)

