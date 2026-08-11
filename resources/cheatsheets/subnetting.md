# Subnetting Cheatsheet

## CIDR to subnet mask quick reference

| CIDR | Subnet mask | # Subnets (from /24) | Hosts per subnet |
|---|---|---|---|
| /24 | 255.255.255.0 | 1 | 254 |
| /25 | 255.255.255.128 | 2 | 126 |
| /26 | 255.255.255.192 | 4 | 62 |
| /27 | 255.255.255.224 | 8 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 32 | 6 |
| /30 | 255.255.255.252 | 64 | 2 |

**Formula:** Hosts = 2^(32 - CIDR) - 2

## OSI model quick reference

| # | Layer | Protocols | Device |
|---|---|---|---|
| 7 | Application | HTTP, DNS, FTP, SMTP | — |
| 6 | Presentation | SSL, TLS | — |
| 5 | Session | NetBIOS | — |
| 4 | Transport | TCP, UDP | — |
| 3 | Network | IP, ICMP | Router |
| 2 | Data Link | Ethernet, MAC | Switch |
| 1 | Physical | Cables, bits | Hub, cable |

## Common ports — must know

| Port | Protocol |
|---|---|
| 22 | SSH |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3389 | RDP |
| 67/68 | DHCP |
| 110 | POP3 |
| 143 | IMAP |
