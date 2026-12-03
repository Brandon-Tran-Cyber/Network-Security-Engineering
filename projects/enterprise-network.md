# Enterprise LAN and Cloud Architecture

Author: Brandon Tran

## Scope, findings and limitations

Academic accounting firm case study. Designed for growth from 24 to 35 staff, using managed switching, firewall-controlled VLANs for staff, guests, printers and management, enterprise wireless authentication where supported, centralized identity and endpoint controls. Applied PPDIOO lifecycle, migration testing, rollback and recovery planning. Source: Brandon_Tran_PPAS_Network_Design.docx. Proposed architecture, not deployed.

## Publication scope

Sanitized educational summary. No original IP addresses, credentials, raw logs or restricted coursework files are included.

## Proposed logical topology
```mermaid
flowchart TD
 I[Internet] --> F[Business firewall]
 F --> S[Managed switch]
 S --> A[Staff VLAN]
 S --> B[Guest VLAN]
 S --> C[Printer VLAN]
 S --> D[Management VLAN]
 F --> E[Approved cloud services]
```

| Proposed flow | Policy |
|---|---|
| Guest to internal | Deny |
| Guest to internet | Allow approved outbound access |
| Staff to printer | Allow required printing services |
| Staff to management | Deny by default |
| Authorized IT to management | Allow approved administration |

Proposed tests: verify DHCP per VLAN, guest isolation, authorized printing, MFA, backup restoration and rollback. No deployed VLAN enforcement or cloud integration claimed.
