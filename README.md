*This project has been created as part of the 42 curriculum by pmendez-*

# Netpractice

## Description

Netpractice is a training project from the 42 curriculum focused on basic computer networking concepts.  
Through a series of incremental exercises, you configure simple topologies made of PCs, switches and routers, assigning IP addresses, subnet masks and default gateways so that all required hosts can communicate.  
The goal is to understand how IP addressing, routing and subnetting work in practice, by solving “broken” network scenarios and exporting the final configuration for each level.

## Instructions

### Running the training interface

- The training interface is launched by opening the `index.html` file in a web browser.
- All exercises are solved directly within this interface by configuring IP addresses, subnet masks, routers, and gateways until each level is correctly configured and validated.

### Exporting configurations
- After successfully completing a level, its configuration must be exported using the `Get my config` option provided in the interface.
- This generates a configuration file corresponding to the completed level.

### Submission requirements
- A total of 10 exported configuration files (one per level) must be placed at the root of the Git repository before submission.

No compilation, installation, or additional dependencies are required for this project.

## Resources

### What is an IP? And Subnet Masks?

![Subnet Masks](img/ip.png)

### What is a switch?

**Imagine the situation in the image below, where "PC 1" wants to send information to "PC 2"**

1. "PC 1" sends the information through his branch onto the Switch.
2. Switch looks in his MAC address table (*) to see if he knows where he has to send the information to.
3. When he enters this step; the solution divides in two possible situations:

	- He has the information in his address table. In this situation, he only 	has to get that information and send the information ASAP to "PC 2".

	- He does not have the information in his address table.
	  In this case, what he will have to do is send a broadcast message to know who has to receive the information.
	  Afterwards, he will save the information in his MAC address table for the next time he has to send the info.


![switch](img/switch.png)

### What is a hub?

**Imagine the situation in the image below, where "PC 1" wants to send information to "PC 2"**

1. "PC 1" sends the information through his branch onto the Hub.
2. Hub does not know who is the "PC 2", so instead of sending them to one of them, he sends it to all the PCs.
Everyone gets the information.

![hub](img/hub_resized.png)
### 