# Network Segmentation

Author: Brandon Tran

Academic COMP-1284 networking lab, collaborative coursework.

## Logical design (illustrative, sanitized)
```mermaid
flowchart TD
 WAN[Lab WAN] --> FG[FortiGate 61F]
 FG --> LAN[Internal LAN]
 FG --> DMZ[DMZ]
 FG --> WIFI[Wireless segment]
 WIFI -. configured quarantine .-> Q[Quarantine network]
```

## Configuration evidence
- Baseline backup: distinct WAN, DMZ and internal hardware-switch interfaces.
- Switch-port exercise: two physical internal ports assigned separate /24 networks; remaining three ports retained in the internal hardware switch.
- Module 11 backup: DMZ addressing changed from baseline.
- Module 12 backup: distinct wireless /24 interface and quarantine VLAN with captive-portal configuration.

These are separate snapshots; the independent-port exercise is not assumed to coexist with the final wireless snapshot.

## Validation and limitations
The module 12 worksheet reports the network working. IPS logs demonstrate WAN-to-DMZ HTTP inspection and dropped critical signatures. Configuration evidence confirms distinct interfaces and addressing, but does not independently prove all inter-zone access restrictions, wireless quarantine enforcement or end-to-end connectivity tests. Nessus scan results were not supplied.

## Recommendations
Use least-privilege inter-zone policies, test permitted and denied flows, isolate management access, verify wireless quarantine, and scan each authorized subnet.

Sources: FortiGate configuration backups, intrusionprevention.log and module12 worksheet. All original IPs, credentials, SSIDs and device identifiers are omitted. No raw school configuration is published.

## Proposed segmentation acceptance matrix

| Source | Destination | Expected policy |
|---|---|---|
| Guest wireless | Internal LAN | Deny |
| WAN | DMZ | Only explicitly published services |
| DMZ | LAN | Deny unless documented dependency |
| Authorized IT | Firewall management | Restricted access |

Test each configuration snapshot independently and record source, destination, service, action and log evidence. These are proposed policies, not verified enforcement results.
