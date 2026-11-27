# Protocol evidence

Real emulation forwards packets through the selected guest operating system. Network Lab Studio does not implement replacements for IOS protocols. Results below apply to Cisco 3725 IOS 12.4(15)T14, not every image or platform. JavaScript simulation results are excluded.

| Technology | Evidence and limits |
| --- | --- |
| Static routing | Real IOS routes and ICMP tested in preceding release validation |
| Default routing | Fresh isolated test: S* route through the peer and remote-loopback ping 5/5 |
| Single-area OSPF | Previous real FULL adjacency, learned route and ping; also exercised in the 60-minute test |
| Multi-area OSPF | Fresh test: backbone area 0, loopbacks in areas 1/2; FULL neighbor, O IA remote route and source-loopback ping 5/5 |
| EIGRP | Fresh test: AS 100 adjacency, D route and source-loopback ping 5/5 |
| eBGP | Fresh test: AS 65001/65002 established, learned B route and source-loopback ping 5/5 |
| iBGP | Not functionally tested. Successful eBGP does not verify iBGP policy or convergence |
| Redistribution | Not tested |
| Route maps / prefix lists / PBR | Not tested; no claim of functional validation |
| VRF-Lite | Not tested |
| VLAN / 802.1Q trunk | Prior real NM-16ESW VLAN 10/20, trunk, isolation, inter-VLAN traffic and restored configuration tests |
| STP | Prior real forwarding-state/traffic observations; topology failover/convergence not validated |
| EtherChannel / HSRP | Not tested |
| GRE | Fresh test: Tunnel0 up/up, GRE/IP encapsulation and tunnel-address ping 5/5 |
| IPsec | Not tested |
| IPv6 / OSPFv3 | Not tested |
| IPv4 ACL | Prior real denied, permitted and ACL-removed traffic tests |
| NAT | Prior real IOS translation table and inside/outside packet evidence |
| QoS | Not tested |
| DHCP / DNS | Prior real four-client DHCP packet exchanges and local DNS query/reply evidence |

Fresh protocol checks were run on 2026-11-26 in a separate two-router lab; original labs were not changed. Each of the five new forwarding checks above completed successfully. A subsequent optional CLI-help enumeration failed when its harness sent `end` after already leaving configuration mode, invoking IOS name resolution. The combined harness therefore ended in failure; remaining help probes were not completed. Its partial failure is not a successful compatibility test. Only `router ?` was captured, listing protocol command families; command recognition alone proves no network behavior. Test guests and their backend were closed afterward.

Previous evidence includes the real 3612-second endurance test on 2026-11-23 and critical device/service retests on 2026-11-26. These are historical evidence, not a new endurance run. Raw console logs and machine-specific evidence are retained locally, excluded from distribution.

Unverified entries are not necessarily unsupported by IOS. Consult the exact image's feature documentation and validate your own exercise; no certification coverage guarantee is made.
