# Network Security Engineering

**Brandon Tran | RRC Polytech cybersecurity student**

Firewall administration, segmentation, infrastructure design and network testing.

## Project index

| Project | Scope |
|---|---|
| [FortiGate firewall and IPS](projects/fortigate-firewall.md) | Term 1 lab |
| [Network segmentation](projects/network-segmentation.md) | Term 1 lab |
| [Enterprise LAN and cloud design](projects/enterprise-network.md) | Term 2 proposal |
| [Apache web prototype](projects/apache.md) | Term 2 coursework |
| [Wireless performance](projects/wireless-performance.md) | Term 2 coursework |
| [Physical network documentation](projects/network-documentation.md) | Term 2 coursework |
| [Linux security administration](projects/linux-security.md) | Cross-term lab summary |

Observed results are distinguished from proposed validation. Original network identifiers and raw evidence are withheld. Localhost examples are illustrative.

[Main portfolio](https://github.com/Brandon-Tran-Cyber/Cybersecurity-homelab)

## Network defense and architecture

The repository combines practical firewall assessment with proposed enterprise architecture. These projects are separate environments and should not be interpreted as one production deployment.

### FortiGate IPS evidence

The March 2026 school log contains five HTTP signature events from WAN to DMZ: three critical Bash function remote-code-execution signature events marked dropped, and two medium Apache header XSS signature events marked detected. Dropped indicates the recorded enforcement action; detected does not establish blocking or successful exploitation.

### Enterprise LAN and cloud design

The PPAS case supports approximately 450 clients, with workforce growth from 24 to 35 over three years. The proposed top-down approach begins with application availability, sensitive financial data, growth, existing assets and budget. The logical design uses a business firewall as VLAN gateway, an 802.1Q trunk to managed PoE switching, access points and approved cloud services.

```mermaid
flowchart TD
 I[Internet and approved cloud] --> F[Business firewall / VLAN gateways]
 F -->|802.1Q trunk| S[Managed PoE switch]
 S --> E[Staff endpoints]
 S --> A[Wireless access points]
 S --> P[Printers and other devices]
```

This diagram represents the proposed PPAS design, not the original school firewall configuration.

## Proposed acceptance testing

Validate permitted and denied inter-VLAN traffic, DHCP/DNS behavior, management access restrictions, logging, wireless capacity and recovery. Test changes in isolation, retain rollback configurations and schedule migration outside critical business periods. No production deployment is claimed.
