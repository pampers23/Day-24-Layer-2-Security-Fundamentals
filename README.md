# Day 24 – Layer 2 Security Fundamentals

## Overview

This lab demonstrates fundamental Layer 2 security features using Cisco Packet Tracer and a Cisco 2960 switch.

The main focus is **Switchport Port Security**, which helps prevent unauthorized devices from accessing a switch port by controlling the MAC addresses permitted on that port.

The lab covers Sticky MAC learning, maximum secure MAC addresses, and the three violation modes: Protect, Restrict, and Shutdown.

## Objectives

- Understand the purpose of Layer 2 switch security.
- Configure Switchport Port Security.
- Learn MAC addresses dynamically using Sticky MAC.
- Limit the number of secure MAC addresses.
- Test unauthorized device access.
- Understand and compare Protect, Restrict, and Shutdown modes.
- Recover a port after a security violation.
- Verify network connectivity after configuration.

## Network Topology

**Devices:**
- 1 × Cisco 2960 Switch
- 2 × PCs

**Connections:**

| Device | Switch Port |
|---|---|
| PC1 | Fa0/1 |
| PC2 | Fa0/2 |

**Cable type:** Copper Straight-Through

## IP Addressing

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 192.168.24.1 | 255.255.255.0 | Not configured |
| PC2 | 192.168.24.2 | 255.255.255.0 | Not configured |

## 1. Verify Initial Connectivity

Before configuring security, verify that both PCs can communicate.

From PC1:

```text
ping 192.168.24.2
```

**Result:** 4 packets sent, 4 received, 0% packet loss.

## 2. Inspect the MAC Address Table

On the switch:

```cisco
enable
show mac address-table dynamic
```

The switch initially learned these addresses:

| MAC Address | Port |
|---|---|
| 00E0.B048.EC92 | Fa0/1 |
| 0000.0C10.DCB7 | Fa0/2 |

PC1's Ethernet MAC address was `00E0.B048.EC92`.

## 3. Enable Port Security

Configure Fa0/1 as an access port and enable Port Security.

```cisco
configure terminal
interface fastEthernet 0/1
switchport mode access
switchport port-security
end
```

Verify:

```cisco
show port-security interface fastEthernet 0/1
```

Initial settings:
- Port Security: Enabled
- Violation Mode: Shutdown
- Maximum MAC Addresses: 1

The default maximum secure MAC address count is one.

## 4. Configure Sticky MAC Learning

Enable Sticky MAC learning:

```cisco
configure terminal
interface fastEthernet 0/1
switchport port-security mac-address sticky
end
```

Generate traffic from PC1:

```text
ping 192.168.24.2
```

Verify the secure MAC address table:

```cisco
show port-security address
```

**Observed result:**

| VLAN | MAC Address | Type | Port |
|---|---|---|---|
| 1 | 00E0.B048.EC92 | SecureSticky | Fa0/1 |

The switch successfully learned PC1's MAC address and added it to the secure MAC address table.

## 5. Test Unauthorized Device Access – Shutdown Mode

Temporarily disconnect PC1 from Fa0/1 and connect PC2 to the same port.

Generate traffic from PC2:

```text
ping 192.168.24.1
```

The ping timed out.

Verify:

```cisco
show port-security interface fastEthernet 0/1
```

**Observed result:**
- Port Status: Secure-shutdown
- Violation Mode: Shutdown
- Last Source Address: 0000.0C10.DCB7
- Security Violation Count: 1

The switch detected PC2's unauthorized MAC address and disabled Fa0/1.

## 6. Recover the Secured Port

Disconnect PC2 and reconnect PC1 to Fa0/1.

Recover the interface:

```cisco
configure terminal
interface fastEthernet 0/1
shutdown
no shutdown
end
```

Verify:

```cisco
show port-security interface fastEthernet 0/1
```

**Observed result:**
- Port Status: Secure-up
- Sticky MAC Addresses: 1
- Total MAC Addresses: 1

The original authorized MAC address remained secured.

Packet Tracer reset the violation counter during interface recovery.

## 7. Test Restrict Violation Mode

Configure Restrict mode:

```cisco
configure terminal
interface fastEthernet 0/1
switchport port-security violation restrict
end
```

Verify:

```cisco
show port-security interface fastEthernet 0/1
```

Temporarily connect PC2 to Fa0/1 and generate traffic:

```text
ping 192.168.24.1
```

**Observed result:**
- Ping timed out.
- Port Status remained Secure-up.
- Violation Mode was Restrict.
- Last Source Address showed PC2's MAC address.

Restrict mode drops unauthorized traffic without shutting down the interface.

**Packet Tracer observation:** The Security Violation Count remained zero in this simulation, despite the unauthorized source appearing in the Last Source Address field.

## 8. Test Protect Violation Mode

Configure Protect mode:

```cisco
configure terminal
interface fastEthernet 0/1
switchport port-security violation protect
end
```

Verify:

```cisco
show port-security interface fastEthernet 0/1
```

Temporarily connect PC2 to Fa0/1 and test:

```text
ping 192.168.24.1
```

**Observed result:**
- Ping timed out.
- Port Status remained Secure-up.
- Violation Mode was Protect.

Protect mode silently drops unauthorized traffic without generating security violation notifications or incrementing the violation counter.

## 9. Restore the Original Topology

Restore the original connections:

- PC1 → Fa0/1
- PC2 → Fa0/2

Verify the Port Security configuration:

```cisco
show port-security interface fastEthernet 0/1
```

Final observed configuration:
- Port Security: Enabled
- Port Status: Secure-up
- Violation Mode: Protect
- Maximum MAC Addresses: 1
- Total MAC Addresses: 1
- Sticky MAC Addresses: 1

The final configured violation mode was Protect.

## 10. Final Connectivity Test

From PC1:

```text
ping 192.168.24.2
```

**Final result:** 4 packets sent, 4 received, 0% packet loss.

The original network topology was successfully restored, and connectivity was verified.

## 11. Save the Configuration

Save the switch configuration:

```cisco
copy running-config startup-config
```

Save the Packet Tracer project using `Ctrl + S`.

## Port Security Violation Modes Comparison

| Feature | Protect | Restrict | Shutdown |
|---|---|---|---|
| Drops unauthorized traffic | Yes | Yes | Yes |
| Port remains operational | Yes | Yes | No |
| Increments violation counter | No | Yes | Yes |
| Generates notifications | No | Yes | Yes |
| Disables the interface | No | No | Yes |

## Key Takeaways

1. Port Security helps control which devices can connect through a switch port.
2. Sticky MAC learning automatically learns and secures a device's MAC address.
3. The maximum MAC address setting controls how many secure devices are permitted.
4. Shutdown mode disables the interface after a security violation.
5. Restrict mode drops unauthorized traffic while keeping the interface operational.
6. Protect mode silently drops unauthorized traffic.
7. A secured interface can be manually recovered using `shutdown` and `no shutdown`.
8. End-to-end connectivity should be verified after restoring the original topology.

## Lab Completion

**Status:** Completed

**Topics Covered:** Layer 2 Security, Switchport Port Security, Sticky MAC Learning, MAC Address Limiting, Security Violation Modes, and Interface Recovery.

**Platform:** Cisco Packet Tracer

**Device:** Cisco Catalyst 2960

**Project File:** `Day-24-Layer-2-Security-Fundamentals.pkt`
