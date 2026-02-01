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

### Core Networking Concepts

**TCP/IP Addressing**: IPv4 uses 32-bit addresses (e.g., 192.168.1.10) split into network and host portions by subnet masks. CIDR notation like /24 = 255.255.255.0 defines 256 addresses (254 usable hosts).

**Subnet Masks**: Separate network ID from host ID. /26 = 255.255.255.192 gives 64 addresses (62 hosts: first/last reserved). Example: 147.27.136.128/26 → hosts 129-190, broadcast 191.

**Default Gateways**: IP address of router interface on local LAN. Hosts send non-local traffic here (e.g., Host A: 92.198.78.10/24 → gateway 92.198.78.1).

**Routers**: Layer 3 devices connecting networks via IP routing tables. Forward packets between subnets/LANs using static/dynamic routes. Static example: `ip route 0.0.0.0 0.0.0.0 163.172.250.1`.

**Switches**: Layer 2 devices using MAC tables for efficient unicast forwarding within VLAN/LAN, reducing broadcast domain vs. hubs.

### OSI Model Layers (Key for NetPractice)

| Layer | Name | Devices/Protocols | NetPractice Role |
|-------|------|-------------------|------------------|
| 7 | Application | HTTP, FTP | End-user apps |
| 6 | Presentation | Encryption, compression | Data formatting |
| 5 | Session | TCP session mgmt | Connection control |
| **4** | **Transport** | **TCP/UDP** | **Reliable delivery** |
| **3** | **Network** | **IP, ICMP, routers** | **Routing, IP addressing** ← **NetPractice focus** |
| **2** | **Data Link** | **Ethernet, switches, MAC** | **LAN switching, ARP** |
| **1** | **Physical** | **Cables, hubs, NICs** | **Bit transmission** |

### What is an IP? And Subnet Masks?

An IP (Internet Protocol) address is a unique numerical label, like 192.168.1.10 (IPv4) or 2001:db8::1 (IPv6), assigned to devices for network identification and communication routing.

What is a Subnet Mask?
A subnet mask, like 255.255.255.0 (/24 in CIDR), separates the IP into network ID (e.g., 192.168.1.0) and host ID (e.g., .10), enabling efficient subnetting and reducing broadcast traffic.

- `/24` indicates a subnet mask with the first 24 bits set to 1 (network portion), written as 255.255.255.0.

- An IPv4 address uses 32 bits total, split into 4 octets (8 bits each), allowing up to 2^(32-24) = 256 addresses (though .0 and .255 are reserved, leaving 254 usable hosts).

![Subnet Masks](img/ip.jpg)

### What is a switch?
A switch is an intelligent Layer 2 (OSI) device that learns MAC addresses and forwards data only to the intended port, reducing collisions and enabling full-duplex communication

For more Switch Information click here:
[Switch Information](https://es.slideshare.net/slideshow/el-hub-y-switch/1483635)

**Imagine the situation in the image below, where "PC 1" wants to send information to "PC 2"**

1. "PC 1" sends the information through his branch onto the Switch.
2. Switch looks in his MAC address table (*) to see if he knows where he has to send the information to.
3. When he enters this step; the solution divides in two possible situations:

	- He has the information in his address table. In this situation, he only 	has to get that information and send the information ASAP to "PC 2".

	- He does not have the information in his address table.
	  In this case, what he will have to do is send a broadcast message to know who has to receive the information.
	  Afterwards, he will save the information in his MAC address table for the next time he has to send the info.


![Switch](img/switch.png)

### What is a hub?
A hub is a basic Layer 1 (OSI) device that connects multiple LAN devices by broadcasting incoming data to all ports, causing collisions and bandwidth sharing

For more Hub Information click here:
[Hub Information](https://www.lenovo.com/mx/es/glosario/que-es-un-hub/?orgRef=https%253A%252F%252Fwww.perplexity.ai%252F)

**Imagine the situation in the image below, where "PC 1" wants to send information to "PC 2"**

1. "PC 1" sends the information through his branch onto the Hub.
2. Hub does not know who is the "PC 2", so instead of sending them to one of them, he sends it to all the PCs.
Everyone gets the information.

![hub](img/hub.png)
### 