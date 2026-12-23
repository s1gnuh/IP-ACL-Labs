# Demo scenarios

Each scenario runs twice, before and after applying the ACLs.

| Scenario | Test | Before ACL | After ACL | Purpose |
| --- | --- | --- | --- | --- |
| 1. Block lateral movement | Sales tries to reach IT, the server and router SSH; IT tries router SSH | Everything is reachable | Sales can only open the web page; IT can still SSH | Least privilege |
| 2. Block access from the Internet | Attacker opens the web page, pings the server, tries router SSH | Everything is reachable | Only the web page opens | Smaller attack surface |
| 3. Block IP spoofing | The ISP router sends packets with a Sales source address | Packets reach the server | Dropped at R1's outside port | Anti-spoofing filtering |

In scenario 3, the ping gets no reply even without ACLs. The evidence is Simulation Mode and the match counter of the deny rule.

Close the demo with the limitation: ACLs cannot detect attacks that pass through the open web port. A firewall and IDS/IPS are also needed.
