# Linux Security Administration and Assessment

Author: Brandon Tran

## Scope, findings and limitations

Academic lab work combining Ubuntu Wazuh deployment and CTF assessment. Documented service management, SSH connectivity, routing troubleshooting, file integrity monitoring, filesystem permissions, log analysis and SUID risk assessment. Recommended least privilege, secure SSH settings and firewall review. UFW hardening, disabling root SSH and enforcing key-only authentication were not verified. Sources: wazuh_lab_build_report.docx and Brandon_Tran_CTF_Lab_Learning_Guide.docx. Not a comprehensive hardening implementation.

## Publication scope

Sanitized educational summary. No original IP addresses, credentials, raw logs or restricted coursework files are included.

## Administration and assessment workflow
| Area | Documented activity | Further validation |
|---|---|---|
| Services | Agent and IDS service management | Review enabled services |
| Network | Address and route troubleshooting | Verify required listeners |
| Integrity | File changes exercised in monitored directory | Correlate each event with alert |
| Permissions | SUID and file access assessment | Review privileged binaries |

Illustrative read-only audit commands (not a claim that all were run):
```bash
systemctl --failed
ss -lntup
ip route
find / -xdev -type f -perm -4000 2>/dev/null
```

Review SSH policy and firewall rules before making changes; preserve authorized administrative access.
