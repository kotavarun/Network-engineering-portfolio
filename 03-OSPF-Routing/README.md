# Project 3: Multi-Router OSPF Routing Network

## Project Overview

Designed and configured a multi-router network using Open Shortest Path First (OSPF) dynamic routing in Cisco Packet Tracer.

The project demonstrates OSPF neighbor formation, route advertisement, routing-table verification and end-to-end network connectivity.

## Network Topology

- 4 Routers
- 3 Switches
- 3 PCs
- 1 Server

## Technologies Used

- Cisco Packet Tracer
- OSPF Dynamic Routing
- IPv4 Addressing
- Cisco IOS CLI
- Routing Table Verification

## OSPF Configuration and Verification

Verified OSPF neighbor relationships on Router 1 using:

#### "show ip ospf neighbor"

Neighbor Router ID| State| Neighbor IP| Interface
|---|---|---|---|
2.2.2.2| FULL/DR| 10.0.12.2| GigabitEthernet0/1
3.3.3.3| FULL/DR| 10.0.13.2| GigabitEthernet0/2

### Routing Table Verification

 Command used: 
 
 "show ip route"

## Verified OSPF routes:

Destination Network| Next Hop
|---|---|
192.168.40.0/24| 10.0.12.2
192.168.50.0/24| 10.0.13.2
0.0.0.0/0 (Default Route)| 10.0.12.2

## Connectivity Testing

Successfully tested connectivity from a PC to the following destinations:

Destination IP| Result
|---|---|
192.168.40.10| Successful
192.168.50.10| Successful

Both ping tests completed successfully.

## Skills Demonstrated

- Configuring and verifying OSPF neighbors
- Understanding dynamic routing
- Reading and interpreting routing tables
- Identifying OSPF-learned routes
- Troubleshooting network connectivity
- Validating end-to-end communication

## Conclusion

Successfully configured and verified a multi-router OSPF network in Cisco Packet Tracer. Confirmed neighbor relationships, learned routes and connectivity to remote network destinations.