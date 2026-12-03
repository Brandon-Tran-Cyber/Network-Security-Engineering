# Apache Web Server Prototype

Author: Brandon Tran

## Scope, findings and limitations

Academic website prototype, November 2026. Used XAMPP and Apache with custom HTTP and HTTPS port configuration, HTML, CSS and JavaScript. Demonstration guide describes home, about, legal and contact pages. HTTPS port configuration alone does not establish trusted TLS or production readiness. Source: Miners_Bank_Demonstration_Guide.docx. Original addresses and account names omitted; source code and live service not published.

## Publication scope

Sanitized educational summary. No original IP addresses, credentials, raw logs or restricted coursework files are included.

## Prototype architecture
```mermaid
flowchart LR
 B[Browser] --> A[Apache via XAMPP]
 A --> H[HTML pages]
 H --> C[CSS and JavaScript]
```

Illustrative local-only Apache configuration, not the original file:
```apache
Listen 127.0.0.1:55080
ServerName localhost:55080
```

Proposed verification: run Apache configuration syntax check, confirm listening socket, open each page, test navigation and JavaScript, and inspect TLS certificate trust separately. Do not expose a development XAMPP instance publicly.
