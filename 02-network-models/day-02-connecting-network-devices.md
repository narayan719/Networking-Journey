# Day 02 — Connecting Network Devices

**Learning Path:** Network Engineering — Beginner to Professional  
**Certification Alignment:** Cisco CCNA 200-301  
**Simulation Environment:** Cisco Packet Tracer  
**Document Status:** Complete (Evidence-Based Technical Report)

---

## 1. Overview

This lab documents the physical interconnection, interface identification, and initial Layer 1/Layer 2 state verification of enterprise networking devices within Cisco Packet Tracer. The primary focus is establishing proper Ethernet cabling between like and unlike devices, enabling administrative router interfaces via the Cisco IOS Command Line Interface (CLI), and verifying physical and line protocol states across routers and switches.

All configurations, command outputs, and topology details in this report are strictly derived from verified practical captures.

---

## 2. Lab Objectives

- Identify physical networking devices and Ethernet interface types (Fast Ethernet and Gigabit Ethernet).
- Select appropriate Ethernet cabling (Copper Straight-Through vs. Copper Crossover) based on device classifications.
- Access Cisco IOS devices via the CLI and transition between User EXEC, Privileged EXEC, and Global Configuration modes.
- Administratively enable router interfaces using the `no shutdown` command.
- Verify interface physical status and line protocol status on Cisco routers and switches.
- Identify, diagnose, and correct common Cisco IOS CLI syntax and mode-specific errors.

---

## 3. Network Topology

The implemented topology consists of two Cisco 2911 routers, two Cisco 2960-24TT switches, and two end-host PCs interconnected via Ethernet cabling. All physical links display green link-state indicators in Packet Tracer, confirming operational Layer 1 connectivity.

![Day 02 Network Topology](images/day-02-topology.png)  
*Figure 1: Complete physical topology in Cisco Packet Tracer showing operational green link indicators across all router, switch, and PC connections.*

### Logical Reconstruction (Mermaid)

```mermaid
graph TB
    subgraph Site_A["Side A"]
        R0["Router0<br/>(Cisco 2911)"]
        SW0["Switch0<br/>(Cisco 2960-24TT)"]
        PC0["PC0<br/>(PC-PT)"]
    end

    subgraph Site_B["Side B"]
        R1["Router1<br/>(Cisco 2911)"]
        SW1["Switch1<br/>(Cisco 2960-24TT)"]
        PC1["PC1<br/>(PC-PT)"]
    end

    R0 ---|"Copper Crossover<br/>(Gi0/0 or Gi0/1 - Exact mapping not verified)"| R1
    R0 ---|"Copper Straight-Through"| SW0
    SW0 ---|"Copper Straight-Through"| PC0
    R1 ---|"Copper Straight-Through"| SW1
    SW1 ---|"Copper Straight-Through"| PC1
```

---

## 4. Network Architecture

The topology demonstrates a multi-layer campus/branch interconnect design:
- **Layer 3 (Routing):** Cisco 2911 routers (`Router0`, `Router1`) serve as network boundary devices connecting distinct LAN segments to a point-to-point router-to-router link.
- **Layer 2 (Switching):** Cisco 2960-24TT switches (`Switch0`, `Switch1`) aggregate end-user devices and forward Ethernet frames based on MAC addresses.
- **End Devices:** `PC0` and `PC1` represent network hosts connected to switch access ports.

> **Architectural Distinction:** This lab establishes **physical connectivity (Layer 1)** and **data link readiness (Layer 2)**. Logical IP addressing (Layer 3) is intentionally unassigned (`unassigned` in CLI output), meaning end-to-end ICMP (`ping`) reachability is not configured or tested at this stage.

---

## 5. Device Inventory

| Device Name | Device Model | Role | OSI Layer | Primary Interfaces Observed |
| :--- | :--- | :--- | :--- | :--- |
| `Router0` | Cisco 2911 | Router | Layer 3 | `GigabitEthernet0/0`, `GigabitEthernet0/1`, `GigabitEthernet0/2`, `Vlan1` |
| `Router1` | Cisco 2911 | Router | Layer 3 | Not verified via CLI |
| `Switch0` | Cisco 2960-24TT | Access Switch | Layer 2 | `Fa0/1` through `Fa0/21` (truncated output) |
| `Switch1` | Cisco 2960-24TT | Access Switch | Layer 2 | Not verified via CLI |
| `PC0` | PC-PT | End Host | Layer 7 (Host) | Not verified via CLI/GUI |
| `PC1` | PC-PT | End Host | Layer 7 (Host) | Not verified via CLI/GUI |

---

## 6. Ethernet Interface Identification

Based on the CLI verification outputs captured in this lab, the following interface standards were observed:

| Interface Type | Prefix / Naming | Speed | Media / Standard | Observed Device |
| :--- | :--- | :--- | :--- | :--- |
| **Fast Ethernet** | `Fa0/1` – `Fa0/21` | 100 Mbps (`a-100`) | `10/100BaseTX` (Copper UTP) | `Switch0` (Cisco 2960-24TT) |
| **Gigabit Ethernet** | `Gi0/0` – `Gi0/2` | 1000 Mbps (1 Gbps) | Copper UTP | `Router0` (Cisco 2911) |
| **SVI (Virtual)** | `Vlan1` | Virtual | Logical Layer 3 Interface | `Router0` |

### Key Technical Differences
- **Fast Ethernet vs. Gigabit Ethernet:** Fast Ethernet supports maximum signaling rates of 100 Mbps over twisted-pair copper (`10/100BaseTX`), commonly used for access-layer switch ports (`Fa0/1`–`Fa0/24` on the 2960-24TT). Gigabit Ethernet supports up to 1000 Mbps (1 Gbps), providing higher bandwidth for router uplinks and inter-router links.

---

## 7. Ethernet Cable Types & Selection Justification

In Cisco Packet Tracer, solid black lines represent **Copper Straight-Through** cables, and dashed black lines represent **Copper Crossover** cables.

| Connection Segment | Device Types | Cable Type Used (Topology) | Engineering Justification |
| :--- | :--- | :--- | :--- |
| `PC0` ↔ `Switch0` | Unlike (Host ↔ Switch) | Copper Straight-Through | Host transmits on pins 1/2 and receives on 3/6; Switch receives on 1/2 and transmits on 3/6. |
| `Switch0` ↔ `Router0` | Unlike (Switch ↔ Router) | Copper Straight-Through | Switch transmits on 3/6 and receives on 1/2; Router transmits on 1/2 and receives on 3/6. |
| `Router0` ↔ `Router1` | Like (Router ↔ Router) | Copper Crossover | Both routers transmit on pins 1/2; TX/RX pairs must be crossed so TX connects to RX. |
| `Switch0` ↔ `Switch1` | Like (Switch ↔ Switch) | Copper Crossover | Both switches transmit on pins 3/6; TX/RX pairs must be crossed to prevent collisions/no-link. |
| `Switch1` ↔ `Router1` | Unlike (Switch ↔ Router) | Copper Straight-Through | Different MDI/MDI-X pinout alignments. |
| `PC1` ↔ `Switch1` | Unlike (Host ↔ Switch) | Copper Straight-Through | Different MDI/MDI-X pinout alignments. |

*Note: **Console cables** (rollover cables) are used for out-of-band CLI management access. While console access is referenced in the log output (`%SYS-5-CONFIG_I: Configured from console by console`), no external console cable connection is depicted in the topology screenshot.*

---

## 8. Physical Connection Design & Layer 1 Connectivity

All six physical links visible in Figure 1 display green triangular indicators in Cisco Packet Tracer. This confirms:
1. Correct cable type selection (TX/RX pairs aligned).
2. Both ends of each link are powered on and administratively enabled.
3. Layer 1 electrical signaling is established.

> **Important Note on `Switch0` Output:** Although the topology shows `Switch0` connected to three devices (`PC0`, `Router0`, and `Switch1`), the captured `show interfaces status` screenshot only shows `Fa0/1` in a `connected` state (`a-full`, `a-100`). Ports `Fa0/2` through `Fa0/21` are `notconnect`. The remaining ports (`Fa0/22`–`Fa0/24` and `Gi0/1`–`Gi0/2`) were not captured in the screenshot and are marked **Not verified**.

---

## 9. Router Interface Configuration

On Cisco routers, physical interfaces are **administratively shut down by default** as a security precaution. Initially, `Router0` displayed all Gigabit Ethernet interfaces as `administratively down / down`.

![Router Interface Configuration](images/day-02-router-configuration.png)  
*Figure 2: Initial CLI inspection on Router0, enabling GigabitEthernet0/0 and GigabitEthernet0/1 with `no shutdown`, and observing link-state transitions.*

### Configuration Sequence Applied on `Router0`

```ios
Router>enable
Router#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  administratively down down
GigabitEthernet0/1     unassigned      YES unset  administratively down down
GigabitEthernet0/2     unassigned      YES unset  administratively down down
Vlan1                  unassigned      YES unset  administratively down down

Router#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#interface gigabitEthernet0/0
Router(config-if)#no shutdown

%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up

Router(config-if)#exit
Router(config)#interface gigabitEthernet0/1
Router(config-if)#no shutdown

%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up

Router(config-if)#exit
Router(config)#end
%SYS-5-CONFIG_I: Configured from console by console
```

### Engineering Analysis of Interface Transitions
- **`GigabitEthernet0/0`:** Immediately transitioned to `up / up` (both physical link and line protocol operational) after `no shutdown`, confirming an active, properly cabled remote device.
- **`GigabitEthernet0/1`:** Initially transitioned to `up / down` (physical link `up`, line protocol `down`) immediately after `no shutdown`. In the subsequent verification capture (Figure 3), `GigabitEthernet0/1` stabilized to `up / up`, confirming the remote interface completed negotiation/came online.
- **`GigabitEthernet0/2` and `Vlan1`:** Intentionally left `administratively down / down` as they are unused.

---

## 10. Interface Status Verification

### Router Verification (`Router0`)
Following configuration and remote-end activation, `show ip interface brief` was executed from User EXEC mode to confirm final operational states:

![Router Interface Verification](images/day-02-interface-verification.png)  
*Figure 3: Final verification on Router0 confirming both GigabitEthernet0/0 and GigabitEthernet0/1 are operational (`up / up`).*

```ios
Router>show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  up                    up
GigabitEthernet0/1     unassigned      YES unset  up                    up
GigabitEthernet0/2     unassigned      YES unset  administratively down down
Vlan1                  unassigned      YES unset  administratively down down
```

### Switch Verification (`Switch0`)
Unlike routers, Cisco Catalyst switch ports are **administratively enabled by default**. On `Switch0`, `show interfaces status` was executed in Privileged EXEC mode to inspect Layer 2 port states:

![Switch Interface Status](images/day-02-switch-status.png)  
*Figure 4: Partial output of `show interfaces status` on Switch0 confirming Fa0/1 is connected at 100 Mbps Full Duplex.*

```ios
Switch>enable
Switch#show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        connected    1          a-full  a-100 10/100BaseTX
Fa0/2                        notconnect   1          auto    auto  10/100BaseTX
...
Fa0/21                       notconnect   1          auto    auto  10/100BaseTX
```

#### Output Breakdown (`Fa0/1`)
- **Status (`connected`):** Physical link is established with an active remote device.
- **Vlan (`1`):** Assigned to the default VLAN 1.
- **Duplex (`a-full`):** Auto-negotiated Full Duplex (simultaneous transmit and receive).
- **Speed (`a-100`):** Auto-negotiated 100 Mbps (Fast Ethernet).
- **Type (`10/100BaseTX`):** Standard copper twisted-pair Ethernet interface.

---

## 11. Summary of Cisco IOS Commands

| Command | IOS Mode | Purpose |
| :--- | :--- | :--- |
| `enable` | User EXEC (`>`) | Transitions to Privileged EXEC mode (`#`). |
| `configure terminal` | Privileged EXEC (`#`) | Enters Global Configuration mode (`(config)#`). |
| `interface gigabitEthernet0/x` | Global Config (`(config)#`) | Enters Interface Configuration mode for the specified port. |
| `no shutdown` | Interface Config (`(config-if)#`) | Administratively enables the interface (removes shutdown state). |
| `exit` / `end` | Config / Sub-config | Steps back one mode (`exit`) or returns directly to Privileged EXEC (`end`). |
| `show ip interface brief` | User / Privileged EXEC | Displays a concise summary of Layer 3 IP addresses, Layer 1 Status, and Layer 2 Protocol states. |
| `show interfaces status` | Privileged EXEC (Switch) | Displays Layer 2 switch port status, VLAN assignment, duplex, speed, and media type. |

---

## 12. Troubleshooting Methodology & CLI Errors Observed

During practical execution, four distinct CLI issues were encountered and resolved. Documenting these errors reinforces proper Cisco IOS troubleshooting habits:

| Error Encountered | CLI Output / Indicator | Root Cause | Resolution |
| :--- | :--- | :--- | :--- |
| `Router>enable show ip imterface brief` | `% Invalid input detected at '^' marker.` | Combined two separate commands on one line, plus a typo (`imterface`). | Execute `enable` first, press Enter, then run `show ip interface brief`. |
| `Router#show interface status` | `% Invalid input detected at '^' marker.` | `show interfaces status` is a Catalyst Switch (Layer 2) command, not supported on Cisco 2911 IOS routers in Packet Tracer. | Use `show ip interface brief` on routers to verify interface status. |
| `Router>show ip interface btief` | `% Invalid input detected at '^' marker.` | Typographical error (`btief` instead of `brief`). | Re-enter command with correct spelling or use `Tab` auto-completion. |
| `Gi0/1` Status `up`, Protocol `down` | Observed after `no shutdown` (Figure 2) | Layer 1 was enabled on `Router0`, but the connected remote interface had not yet completed negotiation or come up. | Enable the remote end interface and re-verify (`up / up` confirmed in Figure 3). |

---

## 13. Key Concepts Demonstrated

- **Physical vs. Logical Connectivity:** Physical links can be `up / up` with green indicators while logical IP addresses remain `unassigned`.
- **Layer 1 vs. Layer 2 Status:** `Status` indicates physical signaling (Layer 1), while `Protocol` indicates framing and keepalive/negotiation readiness (Layer 2).
- **Routers vs. Switches:** Router interfaces default to `administratively down` and require `no shutdown`; switch ports default to active (`notconnect` until a cable is inserted).
- **CLI Context Awareness:** Commands such as `show interfaces status` are platform-specific (switches), whereas `show ip interface brief` works across both routers and switches.

---

## 14. What I Learned & Skills Practiced

- Selecting and justifying straight-through vs. crossover Ethernet cables based on device layers.
- Navigating Cisco IOS privilege levels efficiently using `enable`, `configure terminal`, `exit`, and `end`.
- Interpreting `%LINK-5-CHANGED` and `%LINEPROTO-5-UPDOWN` syslog messages during interface bring-up.
- Reading `show ip interface brief` and `show interfaces status` tables to verify Layer 1/Layer 2 health.
- Diagnosing `% Invalid input detected` errors using the caret (`^`) indicator.

---

## 15. Tools and Technologies

- **Cisco Packet Tracer** (Network simulation platform)
- **Cisco IOS CLI** (Router and switch operating system interface)
- **Markdown & Mermaid.js** (Technical documentation and version-controlled topology visualization)

---

## 16. Practical Evidence Summary

| Evidence File | Original Screenshot | Purpose in Documentation |
| :--- | :--- | :--- |
| `images/day-02-topology.png` | `Screen Shot 2026-12-29 at 21.31.31.png` | Visual proof of complete topology and green Layer 1 link states. |
| `images/day-02-router-configuration.png` | `Screen Shot 2026-12-29 at 11.35.51.png` | Evidence of `Router0` CLI configuration, `no shutdown`, and initial errors. |
| `images/day-02-interface-verification.png` | `Screen Shot 2026-12-29 at 15.28.15.png` | Final `Router0` verification showing `Gi0/0` and `Gi0/1` as `up / up`. |
| `images/day-02-switch-status.png` | `Screen Shot 2026-12-29 at 15.31.09.png` | `Switch0` Layer 2 verification (`Fa0/1` connected, `a-full`, `a-100`). |

*Note: Two uploaded screenshots (`15.28.56.png` and `15.31.37.png`) were identified as duplicates and intentionally excluded to maintain repository cleanliness.*

---

## 17. Conclusion

The physical interconnection and initial Layer 1/Layer 2 verification of the Day 02 network topology were successfully completed. All six physical Ethernet links in Cisco Packet Tracer display operational green status indicators. On `Router0`, both active Gigabit Ethernet interfaces (`Gi0/0` and `Gi0/1`) were administratively enabled and verified in the `up / up` state. On `Switch0`, Fast Ethernet port `Fa0/1` was verified as `connected` with auto-negotiated Full Duplex at 100 Mbps. The network is now physically ready for Layer 3 IP addressing in subsequent labs.

---

## 18. References

- Cisco CCNA 200-301 Official Exam Topics (Domain 1: Network Fundamentals)
- Cisco IOS Interface and Hardware Component Command Reference (`show ip interface brief`, `show interfaces status`)
- IEEE 802.3 Ethernet Standards (`100BASE-TX` / `1000BASE-T`)
