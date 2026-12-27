
Day 01 ¡ª Introduction to Computer Networking & Basic LAN Setup
Overview
This lab is part of my Network Engineering learning journey, focusing on fundamental networking concepts and practical network implementation using Cisco Packet Tracer.
The purpose of this exercise was to understand how computer networks operate, identify essential networking devices, and establish communication between multiple computers within a Local Area Network (LAN).
The lab simulates a basic office network environment where two workstations are connected through a central network switch.
Through this exercise, I explored the relationship between end devices, network interfaces, Ethernet connections, IP addressing, and basic network communication.
Network Topology
Day 01 ¡ª Basic LAN Topology
A simple Local Area Network consisting of two computers connected to a Cisco Catalyst 2960 switch through Ethernet connections.
Network Environment
The simulated environment represents a small office or computer laboratory where multiple workstations require communication within the same local network.
Devices
Device	Model / Type	Device Name
Computer	PC-PT	PC0
Computer	PC-PT	PC1
Network Switch	Cisco Catalyst 2960	SW1
Network Cables	Copper Straight-Through	Ethernet
Network Design
The network uses a centralized switching architecture in which both workstations connect directly to a Layer 2 Ethernet switch.
The switch provides local connectivity and forwards Ethernet frames between connected devices based on their MAC addresses.
Physical Connections
Source Device	Interface	Destination Device	Interface
PC0	FastEthernet0	SW1	FastEthernet0/1
PC1	FastEthernet0	SW1	FastEthernet0/2
Network Architecture
















Both computers are connected to the same Layer 2 switch.
No router is required for communication between these two devices because they belong to the same IP subnet.
IP Addressing Configuration
Each workstation was assigned a unique IPv4 address within the same network.
Configuration	PC0	PC1
IP Address	192.168.1.10	192.168.1.20
Subnet Mask	255.255.255.0	255.255.255.0
Default Gateway	Not configured	Not configured
Network Information
Network Address: 192.168.1.0
Subnet Mask: 255.255.255.0
CIDR Notation: /24
Broadcast Address: 192.168.1.255
Usable Host Range: 192.168.1.1 ¨C 192.168.1.254
Both workstations belong to the same IPv4 network, allowing them to communicate directly through the switch.
Traffic Flow
The communication process between the two computers follows this sequence:
PC0 ¡ú Switch ¡ú PC1
When PC0 sends data to PC1:
1.PC0 identifies the destination IP address.
2.It determines that the destination belongs to its local subnet.
3.If the destination MAC address is unknown, PC0 uses ARP to resolve the IPv4 address.
4.PC0 encapsulates the IP packet inside an Ethernet frame.
5.The switch examines the destination MAC address and forwards the frame through the appropriate port.
6.PC1 receives and processes the Ethernet frame.
7.PC1 can respond to PC0 through the same local network.
Device Roles
1. End Devices ¡ª PC0 and PC1
The computers represent user workstations connected to the local network.
Their responsibilities include:
Generating and receiving network traffic.
Communicating using IP addresses.
Sending and receiving Ethernet frames.
Running network diagnostic commands.
2. Network Switch ¡ª Cisco Catalyst 2960
The switch provides connectivity between the two workstations.
Its primary functions include:
Connecting multiple Ethernet devices.
Learning source MAC addresses.
Maintaining a MAC address table.
Forwarding frames through appropriate switch ports.
Supporting communication within the LAN.
3. Ethernet Transmission Media
Copper Ethernet cables provide the physical communication links between the computers and the switch.
Copper Straight-Through cables were used for the connections.
Key Networking Concepts Demonstrated
Introduction to Computer Networking
Local Area Network (LAN)
Network End Devices
Network Interface Cards (NIC)
Ethernet Communication
Layer 2 Switching
MAC Addressing
IPv4 Addressing
Subnet Masks
ARP (Address Resolution Protocol)
ICMP (Internet Control Message Protocol)
Basic Network Connectivity Testing
Connectivity Verification
Network connectivity can be verified using the ping command.
From PC0:
ping 192.168.1.20
The ping command uses ICMP Echo Request and Echo Reply messages to test communication between devices.
Expected Result: PC0 should receive successful replies from PC1.
Actual Result: [Insert verified Packet Tracer output after completing the test.]
What I Learned
This lab helped establish my understanding of fundamental computer networking concepts and the basic operation of a Local Area Network.
I learned how multiple computers can communicate through a central Layer 2 switch without requiring a router when they belong to the same IP subnet.
I also developed an understanding of the relationship between IPv4 addressing, subnet masks, MAC addresses, ARP and Ethernet frame forwarding.
One important observation was that IP addressing alone does not complete the communication process. Devices also need to resolve link-layer addresses and use appropriate network interfaces to exchange data.
This exercise provides the foundation for more advanced networking concepts, including:
Network Topologies
OSI and TCP/IP Models
Subnetting and VLSM
VLAN Configuration
Inter-VLAN Routing
Static and Dynamic Routing
Network Troubleshooting
Network Security
Skills Practiced
Network Device Identification
Basic Network Topology Design
Cisco Packet Tracer
Ethernet Connectivity
IPv4 Address Configuration
Subnet Mask Configuration
Basic LAN Implementation
ARP and ICMP Fundamentals
Connectivity Testing Using Ping
Network Documentation
Tools and Technologies
Cisco Packet Tracer
IPv4
Ethernet
Layer 2 Switching
ICMP
ARP

Learning Path: Network Engineering ¡ª Beginner to Professional
Lab Category: Networking Fundamentals
Lab Status: Practical verification pending.