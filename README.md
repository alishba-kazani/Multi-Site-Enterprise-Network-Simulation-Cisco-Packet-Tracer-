# Multi-Site-Enterprise-Network-Simulation-Cisco-Packet-Tracer-
This project designs, configures, and validates a segmented multi-site enterprise network in Cisco Packet Tracer, linking a central Headquarters (HQ) with branch offices over routed WAN links and an edge segment.
Project Description: Multi-Site Enterprise Network Simulation (Cisco Packet Tracer)
This project designs, configures, and validates a segmented multi-site enterprise network in Cisco Packet Tracer, connecting a central Headquarters (HQ) to branch offices over routed WAN links with perimeter reachability.

Scope & Architecture
Headquarters (HQ): Centralizes core routing, distribution/access switching, department VLANs (e.g., IT, HR, Sales, Guest), and shared network services (DHCP, DNS, web/internal servers).

Branch Offices: Extend connectivity to remote teams via local access switches and branch routers while isolating local broadcast domains.

WAN & Edge Layer: Interconnects sites using point-to-point serial or routed Ethernet links, applying NAT/PAT at the edge for controlled outbound access.

Protocols & Security Controls
Layer 2 / Layer 3 Switching: Implements 802.1Q trunking and inter-VLAN routing (router-on-a-stick subinterfaces or Layer 3 SVIs).

Dynamic Routing: Deploys OSPF across internal routers for automatic convergence and default-route propagation toward the edge.

Addressing & Services: Combines static IPs for infrastructure/servers with DHCP pools (including reserved exclusions) for endpoints.

Access Control & Hardening: Enforces ACLs to restrict cross-VLAN/guest-to-server traffic and port security on access interfaces.

Verification & Deliverables
Operational Checks: show ip interface brief, show vlan brief, show interfaces trunk, OSPF neighbor adjacency (FULL), and NAT translation tables.

End-to-End Testing: Inter-VLAN and inter-site ICMP reachability, DHCP lease assignment, DNS resolution, and HTTP/service access.

Short Versions (For Reports, Portals, or Resumes)
Abstract (2–3 lines): Designed and simulated a multi-site enterprise network in Cisco Packet Tracer featuring VLAN segmentation, inter-VLAN routing, OSPF dynamic routing, NAT/PAT, DHCP/DNS services, and ACL-based traffic filtering, verified end-to-end via CLI diagnostics.

Resume / Project Bullet: Architected a multi-site Packet Tracer topology linking HQ and branch LANs over WAN links with 802.1Q trunks, OSPF, DHCP/DNS, NAT/PAT, and ACL hardening; validated convergence and reachability using show commands and packet tests.
