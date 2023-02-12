Goals:

To become familiar with Cisco's network emulator tool - Packet Tracer
To gain some more exposure to Address Resolution Protocol and Ethernet and develop a deeper understanding of the relationship between these two protocols.
Overview:

In this lab, you will use Packet Tracer to simulate a small network consisting of 4 computers and a switch.  You will examine the address table of the switch and ARP tables of the computers. Then you will initiate some communication between the machines and watch the frames.  Analysis of the frame contents will help understand how ARP and Ethernet work

To examine the address table of the switch

Click on the switch and the select CLI.   This is the Command Line Interface.   You need to get to the root CLI prompt which looks like Switch#

If the prompt looks like:  Switch>,  then type enable to enter admin mode

If the prompt looks like  Switch (config)#  type exit to get back to the basic mode for admin

Then type show mac-address-table
Review the table format for Mac Address and Port

