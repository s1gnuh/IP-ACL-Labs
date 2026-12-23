# Lab direction

**Securing a Small Enterprise Network Using IP Access Control Lists**

The lab builds a small company in Cisco Packet Tracer: simulate threats, apply ACLs, then verify the results.
The company has a Sales department, an IT department, an internal web server and an Internet connection.

| Protection layer | Threat | ACL type |
| --- | --- | --- |
| Internal segmentation | A compromised Sales PC spreading to IT and the server | Extended |
| Management protection | Unauthorized access to the router | Standard |
| Perimeter filtering | Scanning and IP spoofing from the Internet | Extended |

## Access matrix

This is the shared policy that design, demo and testing all follow.

| From \ To | Web server | IT network | Router management (SSH) |
| --- | --- | --- | --- |
| Sales | Web (HTTP) only | Blocked | Blocked |
| IT | Allowed | Allowed | Allowed |
| Internet | Web (HTTP) only | New connections blocked | Blocked |

ACLs do not track connection state, so a ping from IT to Sales also fails because the reply is blocked.

## Network diagram

```mermaid
flowchart LR
  S["Sales (VLAN 10)<br/>192.168.10.0/24"] --- SW[Switch]
  I["IT (VLAN 20)<br/>192.168.20.0/24"] --- SW
  SW --- R1["Router R1<br/>Applies ACLs"]
  R1 --- W["Web server<br/>192.168.30.10"]
  R1 ---|203.0.113.0/24| ISP[ISP router]
  ISP --- A["Attacker<br/>198.51.100.10"]
```
