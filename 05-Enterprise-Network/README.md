# Varun Technologies – Enterprise Network



## Project Overview



A simulated enterprise departmental network designed and built using Cisco Packet Tracer. The topology connects HR, Finance and IT departments through a central network infrastructure.



## Network Topology



* 1 Router
* 1 Switch
* 6 End Devices (PCs)
* 3 Departmental LANs



## IP Addressing Plan



| Department | Network Address |
|---|---| 
| HR | 192.168.10.0/24 |
| Finance | 192.168.20.0/24 |
| IT | 192.168.30.0/24 |




### Tools Used



* Cisco Packet Tracer
* Cisco IOS CLI
* IPv4 networking



## Project Objectives



* Design a departmental enterprise network.
* Organize devices into separate departmental networks.
* Configure and examine network connectivity.
* Practise network configuration and troubleshooting.



## Project Files



* "Varun\_Technologies\_Enterprise\_Network.pkt" – Packet Tracer simulation.
* "topology.png" – Network topology screenshot.



## Network Validation Results

**Test source:** HR PC0 - 192.168.10.22

Connectivity tests were performed from HR PC0.

| Test | Destination | Result |
|---|---|---|
| Gateway | 192.168.10.1 | Passed |
| HR PC1 | 192.168.10.21 | Passed |
| Finance PC | 192.168.20.21 | Passed |
| IT PC | 192.168.30.21 | Passed |

All four ping tests returned 4 packets sent,
4 received and 0% packet loss.

## Conclusion

Successful connectivity was verified between
the HR PC0, its default gateway, and the tested
HR, Finance and IT PCs.



## Author



Kota Varun



B.Sc. Computer Science – Expected Graduation: June 2027

