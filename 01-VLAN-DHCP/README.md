# Project 2: Inter-VLAN Routing and DHCP Configuration

## Project Overview

This project demonstrates a network configuration using Cisco Packet Tracer, focusing on VLAN segmentation, inter-VLAN communication, and Dynamic Host Configuration Protocol (DHCP).

## Objectives

- Create and configure VLANs.
- Assign switch ports to the appropriate VLANs.
- Configure inter-VLAN routing.
- Configure DHCP for automatic IP address assignment.
- Test network connectivity between devices.

### Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

## Network Configuration

The network is designed to demonstrate communication between multiple VLANs using inter-VLAN routing.

Configuration features to be verified:

- VLAN creation and port assignment.
- Trunk configuration.
- Inter-VLAN routing.
- DHCP address allocation.

## Project Files

- "InterVLAN-DHCP-PROJECT.pkt" – Packet Tracer project file.
- "topology.png" – Network topology diagram.
- "README.md" – Project documentation.

## Network Validation Results


## VLAN Configuration

VLAN ID| Department| Status
|---|---|---|
10| HR| Active
20| IT| Active
30| Finance| Active

### Trunk Configuration

- Interface: GigabitEthernet0/1
- Encapsulation: IEEE 802.1Q
- Status: Trunking
- Allowed VLANs: 1–1005

### Inter-VLAN Routing

Router Interface| IP Address| Status
|---|---|---|
G0/0.10| 192.168.10.1| Up/Up
G0/0.20| 192.168.20.1| Up/Up
G0/0.30| 192.168.30.1| Up/Up

### DHCP Allocation

Department| Assigned IP| Default Gateway
|---|---|---|
HR| 192.168.10.12| 192.168.10.1
IT| 192.168.20.12| 192.168.20.1
Finance| 192.168.30.11| 192.168.30.1

All three DHCP pools successfully provided IP configurations to their respective test PCs.

### Inter-VLAN Connectivity Tests

Source| Destination| Result
|---|---|---|
HR – 192.168.10.12| IT – 192.168.20.12| Passed
HR – 192.168.10.12| Finance – 192.168.30.11| Passed
IT – 192.168.20.12| Finance – 192.168.30.11| Passed

All three ping tests were successful, with four packets received in each test and 0% packet loss.

## Conclusion

Successfully configured and verified three departmental VLANs, 802.1Q trunking, Router-on-a-Stick inter-VLAN routing, and DHCP services.

Connectivity was successfully tested between the HR, IT, and Finance test PCs across VLANs using Cisco Packet Tracer.
