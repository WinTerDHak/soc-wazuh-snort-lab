# SOC Lab with Wazuh and Snort

A small multi-layer Security Operations Center (SOC) lab built on physical and virtual hosts. It combines network intrusion detection (Snort), host monitoring and SIEM (Wazuh) and identity-aware access control (Nginx + Authelia), then tests detection and response with four attack scenarios.

Team project for a technology internship course at the Academy of Cryptography Techniques, 2026.

[Full report (Vietnamese)](soc-wazuh-snort-report.pdf). Some personal information is redacted.

## Contents
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Network design](#network-design)
- [Access flows](#access-flows)
- [Log pipeline](#log-pipeline)
- [Attack scenarios and results](#attack-scenarios-and-results)
- [Problems solved](#problems-solved)
- [Limitations](#limitations)
- [Future work](#future-work)
- [Team](#team)

## Architecture
```mermaid
flowchart LR
    U[Internet users] -->|HTTPS| F[pfSense + Snort]
    F -->|NAT| N[Nginx reverse proxy]
    N <-->|auth_request| A[Authelia MFA]
    N --> M[Proxmox / Wazuh UI]
    N --> G[Apache Guacamole]
    N -->|public web, no MFA| T[Tenant VMs]
    G -->|SSH / RDP| T
    G --> D[(MariaDB)]
    F -.->|Syslog UDP 514| W[Wazuh server]
    N -.->|Agent TCP 1514| W
    T -.->|Agent TCP 1514| W
    D -.->|Agent TCP 1514| W
```

Design principles: identity-based authentication, least privilege (default deny), defense in depth and separation of the control plane from the data plane.

## Technology stack
| Role | Technology |
|---|---|
| Firewall and gateway | pfSense (physical host) |
| Network IDS | Snort on pfSense |
| SIEM and HIDS | Wazuh server (separate physical host) and agents |
| Virtualization | Proxmox VE |
| Reverse proxy | Nginx with self-signed TLS |
| Multi-factor authentication | Authelia (password + OTP) |
| Remote access gateway | Apache Guacamole 1.5.5, guacd, Tomcat 9 |
| Database | MariaDB |
| Attack machine | Arch Linux with Nmap and ffuf |

## Network design
| VLAN | Zone | Subnet | Policy |
|---|---|---|---|
| 10 | Management and identity | 10.0.10.0/24 | Proxy, authentication and management interfaces |
| 20 | Security | 10.0.20.0/24 | Wazuh server, receives agent traffic on 1514/1515 |
| 30 | Tenant DMZ | 10.0.30.0/24 | No access back to VLAN 10, no traffic between VMs |
| 40 | Database | 10.0.40.0/24 | No inbound Internet access, database port open to VLAN 30 |

pfSense routes between VLANs over an 802.1Q trunk. Proxmox Firewall adds isolation between VMs. Management ports such as SSH and RDP are not exposed to the Internet. The full rule table is in Appendix A of the report.

## Access flows
- **Administrator:** HTTPS to Nginx, then Authelia MFA, then Proxmox, pfSense or Wazuh.
- **Tenant:** Authelia MFA, then Guacamole in the browser. Role-based access limits each tenant to their own VM.
- **Public user:** Nginx forwards directly to the tenant web server without authentication.

## Log pipeline
| Source | Transport | Data |
|---|---|---|
| pfSense / Snort | Syslog, UDP 514 | Snort alerts |
| Tenant VMs | Wazuh agent, TCP 1514 | auth.log, syslog |
| Nginx | Wazuh agent, TCP 1514 | access.log, error.log |
| MariaDB | Wazuh agent, TCP 1514 | Database error log |

A custom Wazuh decoder extracts the Snort ID, description, classification, priority, protocol, IPs and ports from pfSense syslog messages (Appendix B).

## Attack scenarios and results

### 1. Aggressive enumeration scan
```bash
sudo nmap -sS -p- -T4 -A 192.168.1.50
```
- Snort detected probes on database and VNC ports, Nmap OS detection and the Nmap Scripting Engine (level 8, rule 100002, MITRE T1046).
- Wazuh correlated repeated Nginx HTTP 400 errors (rule 31101) into a level 10 alert (rule 31151, MITRE T1595.002).

### 2. Evasive stealth scan
```bash
sudo nmap -sS -f -D RND:10 192.168.1.50
```
- Snort still detected the fragmented scan against database ports.
- **Partial success:** alerts came from 11 source IPs (1 real, 10 decoys), so the real attacker could not be singled out.

### 3. Brute force against the login API
`ffuf` sent repeated failed logins to the Authelia first-factor API.
- Authelia returned 401 and Wazuh recorded the failed logins.
- The `firewall-drop` Active Response blocked the attacker IP for 300 seconds, while another device could still access the system.

### 4. File integrity monitoring
A test file was created in `/var/www/html` on a tenant VM.
- The Wazuh FIM module raised "File added to the system" (rule 554, level 5).

## Problems solved
| Problem | Cause | Fix |
|---|---|---|
| Wazuh did not parse Snort fields | pfSense syslog prefix did not match the default decoder | Custom decoder |
| pfSense WebGUI unavailable | Unstable USB-to-LAN adapter | Better adapter, fewer dashboard widgets |
| Wazuh server crashed | Indexer exceeded available resources | Limited indexer memory, disabled unneeded modules |
| Slow network through the gateway | USB 2.0 port on the pfSense host | Swapped the pfSense and Wazuh hosts to use USB 3.0 |
| Guacamole could not reach guacd | guacd bound to IPv6 loopback | Bound to 127.0.0.1 |
| Tomcat 9 missing from Debian 12 | Removed from repositories | Standalone install with a systemd service (Appendix C) |

## Limitations
- Decoy scans create alert noise and make attribution harder.
- No TLS inspection, so Snort cannot inspect HTTPS content.
- Active Response can block legitimate users if rules are not tuned.
- Single-node deployment can be overloaded by high log volume.

## Future work
- Proxmox cluster with distributed storage for high availability.
- Threat intelligence (MISP, VirusTotal) and EDR-style monitoring.
- TLS inspection.
- SOAR playbooks with approval workflows.
- A control panel for tenants.

## Team
- Vũ Văn Thắng
- Võ Lê Chí Bảo
- Lều Thanh Tùng
- Nguyễn Đức Mạnh
- Nguyễn Thanh Hòa
