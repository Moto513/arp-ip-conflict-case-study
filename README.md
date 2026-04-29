# arp-ip-conflict-case-study
Case study of IP conflict caused by abnormal ARP behavior


# ARP-related IP Conflict Troubleshooting (Case Study)

Investigated a network issue where multiple devices simultaneously reported IP conflicts after a system update.
Through log and packet analysis, identified that the root cause was abnormal ARP behavior at the network level, not an actual IP duplication.

This case highlights the importance of analyzing MAC address mappings and ARP traffic when troubleshooting Layer 2 issues.


## What I Did

- Investigated a network issue where multiple devices reported IP conflicts simultaneously
- Reviewed and analyzed system logs and packet capture results
- Identified abnormal ARP behavior where a single MAC address responded to multiple IPs
- Coordinated with internal engineering teams to confirm the root cause
- Concluded that the issue originated from a network device (router), not the monitored system



## Skills Involved

- Basic Layer 2 / Layer 3 troubleshooting
- Understanding of ARP and MAC address behavior
- Log and packet capture interpretation
- Root cause analysis based on observed data
- Communication with internal engineering teams


# IP Conflict Issue Caused by Abnormal ARP Behavior (Case Study)

## Overview

After a firmware upgrade, a network video recorder (NVR) began reporting continuous "IP conflict" alarms across all connected cameras.

This document summarizes the investigation process, findings, and root cause from a network troubleshooting perspective.

---

## Environment

- Router: 192.168.1.1
- NVR: 192.168.1.100
- Cameras:
  - 192.168.1.101
  - 192.168.1.102
  - 192.168.1.103
  - 192.168.1.104
- Topology:
  - Cameras directly connected to PoE ports on the NVR
  - Single LAN segment

---

## Symptoms

- IP conflict alarms triggered on all cameras simultaneously
- Issue started immediately after firmware upgrade and reboot
- No change in IP addressing scheme
- Issue persisted even after:
  - Reassigning IP addresses
  - Factory reset
  - Firmware downgrade

---

## Initial Hypotheses

- Duplicate IP addresses
- DHCP misconfiguration
- Firmware defect
- Network instability

---

## Investigation

### 1. Log Analysis

System logs showed the following recurring pattern:

- Network disconnection event (WAN)
- Device reconnects
- IP conflict alarms triggered for multiple cameras at the same time

This behavior does not match a typical IP conflict scenario.

---

### 2. Packet Capture Analysis

Packet capture revealed:

All camera IP addresses were associated with the same MAC address.

Example:

192.168.1.101 → XX:XX:XX:XX:XX:XX  
192.168.1.102 → XX:XX:XX:XX:XX:XX  
192.168.1.103 → XX:XX:XX:XX:XX:XX  
192.168.1.104 → XX:XX:XX:XX:XX:XX  

---

### 3. MAC Address Identification

The MAC address observed in ARP responses was identified as belonging to the router (192.168.1.1).

---

## Root Cause

The router was responding to ARP requests for multiple IP addresses using its own MAC address.

This resulted in incorrect ARP table entries across the network.

As a result:

- The NVR detected that a single IP was associated with multiple MAC addresses
- This triggered IP conflict alarms

---

## Technical Explanation

### Expected Behavior

Each IP address should map to a unique MAC address:

192.168.1.101 → Camera 1 MAC  
192.168.1.102 → Camera 2 MAC  

---

### Observed Behavior

Multiple IP addresses mapped to the same MAC address (router):

192.168.1.101 → Router MAC  
192.168.1.102 → Router MAC  

---

### Interpretation

This behavior is not consistent with normal ARP operation.

Possible causes include:

- ARP Proxy behavior
- Misconfigured network feature
- Firmware issue in router
- ARP anomaly (similar to spoofing patterns)

---

## Why the Issue Appeared After Firmware Upgrade

The detection mechanism in the NVR may have been enhanced or become more strict.

Previously unnoticed ARP inconsistencies became visible after the upgrade.

---

## Resolution Approach

To isolate the root cause, the following tests were recommended:

1. Replace the router with a different model
2. Introduce a switch with ARP inspection capability

---

## Key Learnings

### 1. Always check MAC addresses, not only IP addresses

Problems that appear to be IP-related may originate from Layer 2 behavior.

---

### 2. Simultaneous failure across multiple devices is a strong indicator

It usually points to a shared component such as:

- Router
- Switch
- Network segment

---

### 3. Packet capture is critical

Without ARP-level visibility, this issue could be misdiagnosed as a device failure.

---

### 4. Detection vs Root Cause

A system reporting an issue is not always the origin of the problem.

---

## Keywords

- ARP
- MAC address
- ARP anomaly
- IP conflict detection
- Packet capture
- Layer 2 troubleshooting

---

## Summary

This issue appeared to be an IP conflict, but was actually caused by abnormal ARP behavior at the network level.

Accurate diagnosis required analysis at the MAC and ARP level, not just IP configuration.





## Network Behavior (Visualization)

```mermaid
graph TD
    PC[Client Device]
    Router[Router 192.168.1.1]
    IPC1[Camera 192.168.1.101]
    IPC2[Camera 192.168.1.102]
    IPC3[Camera 192.168.1.103]
    IPC4[Camera 192.168.1.104]
    NVR[NVR]

    PC --> Router
    Router --> NVR
    NVR --> IPC1
    NVR --> IPC2
    NVR --> IPC3
    NVR --> IPC4

    Router -- Abnormal ARP --> IPC1
    Router -- Abnormal ARP --> IPC2
    Router -- Abnormal ARP --> IPC3
    Router -- Abnormal ARP --> IPC4
