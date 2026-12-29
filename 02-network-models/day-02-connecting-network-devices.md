
# Day 02 — Connecting Network Devices

**Learning Path:** Network Engineering — Beginner to Professional  
**Study Track:** CCNA 200-301  
**Lab Category:** Networking Fundamentals  
**Platform:** Cisco Packet Tracer  
**Lab Focus:** Ethernet Interfaces, Cable Types and Physical Connectivity

---

## 1. Overview

This practical lab is part of my Network Engineering learning journey, focusing on the physical connectivity of network devices and the fundamental concepts of Ethernet communication.

The objective of this exercise was to understand how different networking devices are physically interconnected within a network infrastructure, identify Ethernet interfaces, select appropriate cable types, and inspect the operational status of network interfaces using Cisco IOS commands.

Using Cisco Packet Tracer, I designed a small network environment consisting of two workstations, two Layer 2 switches, and two routers.

The exercise introduces the physical infrastructure required to establish communication between network devices and provides an understanding of how cables, interfaces, and networking hardware work together.

Particular attention was given to:

- Ethernet interface identification.
- Fast Ethernet and Gigabit Ethernet.
- Straight-through and crossover cables.
- Physical network connections.
- Router interface activation.
- Switch port status verification.
- Basic Cisco IOS troubleshooting.

## 2. Lab Objectives

The primary objectives of this exercise were:

1. Identify different Ethernet interfaces available on Cisco networking devices.
2. Understand the difference between Fast Ethernet and Gigabit Ethernet interfaces.
3. Understand the purpose and application of Ethernet cable types.
4. Establish physical connections between PCs, switches, and routers.
5. Understand the relationship between device types and cable selection.
6. Configure router interfaces using Cisco IOS commands.
7. Inspect interface operational states.
8. Understand the difference between physical connectivity and logical network communication.
9. Develop basic network troubleshooting skills.

## 3. Network Topology

### 3.1 Network Architecture

The lab topology consists of two separate local network segments connected through an inter-router Ethernet connection.

Each segment contains:
- One workstation.
- One Cisco Catalyst 2960 switch.
- One Cisco 2911 router.

The switches provide local Layer 2 connectivity, while the routers provide Layer 3 interfaces for connecting separate networks.

### 3.2 Logical Network Diagram

```text
        NETWORK SEGMENT 1              NETWORK SEGMENT 2

             PC0                            PC1
              |                              |
         FastEthernet                   FastEthernet
              |                              |
         +---------+                    +---------+
         |   SW1   |                    |   SW2   |
         |  2960   |                    |  2960   |
         +---------+                    +---------+
              |                              |
          Gi0/2                          Gi0/2
              |                              |
          Gi0/0                          Gi0/0
         +---------+                    +---------+
         |   R1    |--------------------|   R2    |
         |  2911   |      Gi0/1         |  2911   |
         +---------+                    +---------+
```

**Note:** The diagram represents the intended physical arrangement. The router-to-router connection is a direct Ethernet link, not a configured WAN service.

## 4. Device Inventory

The following devices were selected for the practical exercise.

| Device | Model | Quantity | Primary Role |
|---|---|---:|---|
| PC | PC-PT | 2 | End-user communication |
| Switch | Cisco Catalyst 2960 | 2 | Layer 2 connectivity |
| Router | Cisco 2911 | 2 | Layer 3 connectivity |
| Ethernet cables | Copper | 6 | Physical connectivity |

### 4.1 End Devices — PCs

PC0 and PC1 represent user workstations connected to their respective local network segments.

Their functions include:
- Generating and receiving network traffic.
- Connecting to the network through Ethernet NICs.
- Communicating with other network devices.
- Supporting network testing and troubleshooting.

### 4.2 Cisco Catalyst 2960 Switches

The Cisco Catalyst 2960 switches operate primarily at OSI Layer 2.

Their responsibilities include:
- Connecting multiple Ethernet devices.
- Learning source MAC addresses.
- Maintaining a MAC address table.
- Forwarding Ethernet frames.
- Providing connectivity between local network devices.

A Layer 2 switch uses MAC addresses to determine where Ethernet frames should be forwarded.

### 4.3 Cisco 2911 Routers

The Cisco 2911 routers provide Layer 3 networking capabilities.

Their responsibilities include:
- Connecting separate IP networks.
- Forwarding packets based on destination IP addresses.
- Maintaining routing information.
- Providing interfaces for connecting different network segments.

For this exercise, the routers are physically interconnected. IP addressing and routing configuration are outside the primary scope of this lab.

## 5. Ethernet Interface Identification

An Ethernet interface is the physical or logical network port through which a device communicates with another network device.

Different interfaces support different transmission speeds and capabilities.

### 5.1 Fast Ethernet

Fast Ethernet provides a theoretical transmission speed of 100 Mbps.

Common interface naming:

```text
FastEthernet0/1
FastEthernet0/2
```

Abbreviated form:

```text
Fa0/1
Fa0/2
```

Fast Ethernet is commonly found on older switches and network devices.

### 5.2 Gigabit Ethernet

Gigabit Ethernet provides a theoretical transmission speed of 1 Gbps, equivalent to 1000 Mbps.

Common interface naming:

```text
GigabitEthernet0/0
GigabitEthernet0/1
```

Abbreviated form:

```text
Gi0/0
Gi0/1
```

Gigabit Ethernet is commonly used for higher-speed network connections, including switch uplinks and router interfaces.

### 5.3 Interface Comparison

| Feature | Fast Ethernet | Gigabit Ethernet |
|---|---|---|
| Standard speed | 100 Mbps | 1 Gbps |
| Equivalent speed | 0.1 Gbps | 1000 Mbps |
| Common abbreviation | Fa | Gi |
| Common application | Access connections | Uplinks and high-speed connections |

**Important:** The actual negotiated speed depends on the capabilities and configuration of both connected interfaces.

## 6. Ethernet Cable Types

Ethernet cables provide the physical transmission medium between network devices.

Selecting the correct cable type is an important part of establishing physical connectivity.

### 6.1 Copper Straight-Through Cable

A straight-through cable traditionally connects different Ethernet device types.

Typical applications:

- PC to Switch.
- Router to Switch.

Both cable ends use the same pin arrangement.

### 6.2 Copper Crossover Cable

A crossover cable traditionally connects similar Ethernet interface types.

Typical applications:

- Switch to Switch.
- Router to Router.
- PC to PC.

The transmit and receive wire pairs are crossed between the two ends.

### 6.3 Console Cable

A console cable provides out-of-band management access to networking devices.

Typical applications:

- PC to Router Console.
- PC to Switch Console.

It allows an administrator to access the device CLI without requiring an operational Ethernet network connection.

A console cable is not used for ordinary Ethernet data communication.

### 6.4 Cable Selection Comparison

| Connection | Traditional Cable |
|---|---|
| PC to Switch | Straight-through |
| Router to Switch | Straight-through |
| Switch to Switch | Crossover |
| Router to Router Ethernet | Crossover |
| PC to Router Ethernet | Straight-through |
| PC to Console Port | Console |

**Technical note:** Modern Ethernet equipment commonly supports Auto-MDI/MDIX, which automatically adjusts transmit and receive pair assignments. Consequently, the traditional crossover requirement is not universal. The cable-selection exercise uses the traditional rules to develop foundational knowledge.

## 7. Physical Connection Design

The following connection plan defines the intended physical connections between the devices.

| No. | Source Device | Source Interface | Destination Device | Destination Interface | Cable |
|---:|---|---|---|---|---|
| 1 | PC0 | Fa0 | SW1 | Fa0/1 | Straight-through |
| 2 | PC1 | Fa0 | SW2 | Fa0/1 | Straight-through |
| 3 | SW1 | Gi0/1 | SW2 | Gi0/1 | Crossover |
| 4 | SW1 | Gi0/2 | R1 | Gi0/0 | Straight-through |
| 5 | SW2 | Gi0/2 | R2 | Gi0/0 | Straight-through |
| 6 | R1 | Gi0/1 | R2 | Gi0/1 | Crossover |

The connection plan helps ensure that every device is connected through the intended interface.

It also provides a reference for troubleshooting physical connectivity problems.

## 8. Physical Layer Connectivity

Physical connectivity is the first requirement for communication between network devices.

Before devices can exchange network traffic, the physical connection must be established successfully.

The physical layer is responsible for transmitting raw bits across the communication medium.

In an Ethernet environment, this involves:
- Physical Ethernet ports.
- Cable connections.
- Electrical or optical signaling.
- Link negotiation.
- Transmission speed and duplex negotiation.

### 8.1 Understanding Link Status

When an Ethernet cable is connected, the interfaces attempt to establish a physical link.

The operational condition of an interface is commonly represented using two states:

**Interface Status:**

- Up: The interface is enabled and its physical link is operational.
- Down: The physical link is not operational or the interface cannot establish connectivity.

**Line Protocol Status:**

- Up: The data-link layer protocol is operational.
- Down: The data-link layer is not operational.

A common operational state is:

```text
GigabitEthernet0/0    up    up
```

This indicates that both the physical interface and its line protocol are operational.

An interface can also show:

```text
GigabitEthernet0/0    administratively down    down
```

This indicates that the interface has been manually disabled through its configuration.

## 9. Router Interface Configuration

Cisco router Ethernet interfaces may be administratively disabled by default.

The `no shutdown` command enables an administratively disabled interface.

### 9.1 Accessing Privileged EXEC Mode

The router CLI initially displays a user EXEC prompt:

```text
Router>
```

Enter privileged EXEC mode:

```bash
enable
```

The prompt changes to:

```text
Router#
```

### 9.2 Entering Global Configuration Mode

```bash
configure terminal
```

The prompt changes to:

```text
Router(config)#
```

### 9.3 Enabling the Connected Interfaces

For Router R1:

```bash
interface gigabitEthernet0/0
no shutdown
exit

interface gigabitEthernet0/1
no shutdown
exit
```

Repeat the same procedure on Router R2 for its connected interfaces.

Exit configuration mode:

```bash
end
```

### 9.4 Verifying Router Interfaces

Use:

```bash
show ip interface brief
```

This command provides a summarized view of:
- Interface names.
- IP addresses.
- Interface status.
- Line protocol status.

Expected operational state for connected and enabled interfaces:

```text
Interface              IP-Address    Status    Protocol
GigabitEthernet0/0     unassigned    up        up
GigabitEthernet0/1     unassigned    up        up
```

The above is an illustrative expected result, not recorded lab output.

No IP addresses are assigned in this exercise.

## 10. Switch Interface Verification

Switch interface verification is necessary to confirm that Ethernet ports are operational.

During the lab, the following command was initially attempted:

```bash
show interface status
```

The switch returned:

```text
% Invalid input detected at '^' marker.
```

### 10.1 Understanding the CLI Error

The command was entered using the singular keyword `interface`.

The appropriate command on supported Cisco IOS switch platforms is:

```bash
show interfaces status
```

The command uses the plural keyword `interfaces`.

### 10.2 Correct Verification Procedure

First, enter privileged EXEC mode:

```bash
enable
```

Then execute:

```bash
show interfaces status
```

This command provides a summary of switch interfaces, including:

- Port identifier.
- Port name.
- Operational status.
- VLAN assignment.
- Duplex mode.
- Speed.
- Media type.

### 10.3 Alternative Verification Command

If the switch model or Packet Tracer IOS implementation does not support the status command, use:

```bash
show interfaces
```

For an individual port:

```bash
show interfaces fastEthernet0/1
```

For the Gigabit Ethernet interface:

```bash
show interfaces gigabitEthernet0/1
```

These commands provide more detailed interface information.

**Troubleshooting lesson:** Cisco IOS commands must be entered using the correct syntax. The available command set can also differ between device models and simulated IOS implementations.

## 11. Verification Methodology

The following checks should be performed before considering the physical connectivity lab complete.

| No. | Verification | Method | Expected Result |
|---:|---|---|---|
| 1 | PC connections | Inspect Packet Tracer links | Correct ports connected |
| 2 | Switch connections | Inspect port indicators | Operational links |
| 3 | Router connections | `show ip interface brief` | Connected interfaces up/up |
| 4 | Switch interfaces | `show interfaces status` | Connected ports connected |
| 5 | Cable selection | Inspect physical topology | Correct intended cable types |
| 6 | Interface activation | `no shutdown` | Interfaces enabled |

Physical connectivity does not automatically prove that end-to-end IP communication works.

IP addressing, routing and other logical configurations are separate requirements.

## 12. Troubleshooting Methodology

Network troubleshooting should follow a systematic process rather than changing configurations randomly.

### Problem 1: Interface is administratively down

**Possible cause:** The router interface has been disabled in its configuration.

**Verification:**

```bash
show ip interface brief
```

**Solution:**

```bash
configure terminal
interface gigabitEthernet0/0
no shutdown
```

### Problem 2: Interface remains down

Possible causes include:

- Ethernet cable is disconnected.
- Incorrect interface was selected.
- The connected device is powered off.
- Incorrect cable or incompatible physical interface.
- Remote interface is disabled.

**Troubleshooting approach:**

1. Inspect the cable connections.
2. Verify the selected interfaces.
3. Check the status of both connected devices.
4. Confirm that the remote interface is enabled.
5. Recheck the interface status.

### Problem 3: Invalid IOS Command

Possible cause:

- Incorrect command syntax.
- Incorrect keyword.
- Command entered in an unsupported mode.
- Device model does not support the command.

**Troubleshooting approach:**

Use Cisco IOS help:

```bash
?
```

For command completion:

```bash
show interfaces ?
```

The question mark displays available commands or parameters at the current position.

This is a useful skill when working with Cisco devices.

## 13. Key Concepts Demonstrated

This lab introduces and reinforces the following networking concepts:

- Physical Network Connectivity.
- Ethernet Communication.
- Fast Ethernet.
- Gigabit Ethernet.
- Ethernet Interface Identification.
- Straight-Through Cables.
- Crossover Cables.
- Console Connections.
- Layer 1 Fundamentals.
- Layer 2 Switching.
- Router Interfaces.
- Cisco IOS Command-Line Interface.
- Interface Activation.
- Interface Status Verification.
- Network Troubleshooting.

## 14. What I Learned

This practical exercise helped strengthen my understanding of how network devices are physically interconnected and how Ethernet interfaces operate within a network infrastructure.

I learned that network connectivity begins with the correct physical connections between devices. Selecting the correct interface and cable type is important when designing and implementing a network.

I also explored the difference between Fast Ethernet and Gigabit Ethernet and learned how interface naming conventions identify different network ports.

Another important learning outcome was understanding the role of the `no shutdown` command in enabling router interfaces.

During switch verification, I encountered an invalid command error while attempting to inspect interface status. This highlighted the importance of accurate Cisco IOS command syntax and the usefulness of built-in CLI assistance.

The exercise also reinforced the distinction between physical connectivity and logical communication. A physically connected network does not necessarily mean that devices can exchange IP packets successfully. Additional configurations, including IP addressing and routing, may be required.

This knowledge provides a foundation for subsequent practical exercises involving IPv4 addressing, VLANs, routing and network troubleshooting.

## 15. Skills Practiced

- Cisco Packet Tracer Network Design.
- Network Device Identification.
- Ethernet Interface Identification.
- Cable Selection.
- Physical Network Connectivity.
- Router Interface Management.
- Cisco IOS CLI Navigation.
- Interface Status Verification.
- Basic Network Troubleshooting.
- Technical Network Documentation.

## 16. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation |
| Cisco Catalyst 2960 | Layer 2 switching |
| Cisco 2911 | Routing |
| Ethernet | Network connectivity |
| IPv4 | Network-layer addressing concepts |
| Cisco IOS CLI | Device configuration and verification |

## 17. Practical Evidence

The following evidence should be attached to this report after the corresponding tests have been performed.

| Evidence | Description | Status |
|---|---|---|
| Topology screenshot | Complete Packet Tracer topology | To be attached |
| Router R1 output | `show ip interface brief` | To be verified |
| Router R2 output | `show ip interface brief` | To be verified |
| Switch SW1 output | Interface status | To be verified |
| Switch SW2 output | Interface status | To be verified |
| Packet Tracer project | `.pkt` project file | To be saved |

## 18. Conclusion

This lab provided practical exposure to the physical connectivity requirements of a small network infrastructure.

By working with PCs, Cisco Catalyst switches and Cisco routers, I explored Ethernet interface identification, cable selection, physical connection design and interface verification.

The exercise also introduced basic Cisco IOS troubleshooting practices, particularly the importance of command syntax and interface operational states.

Understanding these fundamentals is essential before moving toward more advanced network engineering topics such as VLAN configuration, trunking, inter-VLAN routing, static routing and dynamic routing protocols.

**Next Practical:** Day 03 — OSI Model, DHCP and Packet Analysis.

---

**Repository:** Networking Journey  
**Lab Day:** 02  
**Lab Status:** In progress — final physical connectivity verification and evidence pending.
