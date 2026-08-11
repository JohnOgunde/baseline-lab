# Domain 1 — Networking Concepts

**Weight:** 23% of exam | **Status:** In progress

---

## OSI Model — 7 Layers

| Layer | Name | Key protocols / functions | Memory hook |
|---|---|---|---|
| 7 | Application | HTTP, HTTPS, FTP, DNS, SMTP | What the user sees |
| 6 | Presentation | SSL/TLS, encryption, compression | Translator |
| 5 | Session | NetBIOS, PPTP | Opens and closes sessions |
| 4 | Transport | TCP, UDP | Delivery — reliable or fast |
| 3 | Network | IP, ICMP, routing | Addressing and routing |
| 2 | Data Link | Ethernet, MAC addresses, switches | Frame delivery on local network |
| 1 | Physical | Cables, NICs, hubs | Raw bits over wire |

**Memory trick:** *"All People Seem To Need Data Processing"* (top to bottom) or *"Please Do Not Throw Sausage Pizza Away"* (bottom to top)

**Key exam point:** Switches operate at Layer 2. Routers operate at Layer 3. Firewalls often at Layer 3–7.

---

## TCP vs UDP

| | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (3-way handshake) | Connectionless |
| Reliability | Guaranteed delivery, retransmission | No guarantee |
| Speed | Slower | Faster |
| Use cases | HTTP, email, file transfer | DNS, streaming, VoIP, gaming |

**3-way handshake:** SYN → SYN-ACK → ACK

---

## Common Port Numbers — Must Memorise

| Port | Protocol | Use |
|---|---|---|
| 20/21 | FTP | File transfer (20=data, 21=control) |
| 22 | SSH | Secure remote access |
| 23 | Telnet | Unsecure remote access (don't use) |
| 25 | SMTP | Sending email |
| 53 | DNS | Domain name resolution |
| 67/68 | DHCP | IP address assignment |
| 80 | HTTP | Web traffic (unencrypted) |
| 110 | POP3 | Receiving email |
| 143 | IMAP | Receiving email (synced) |
| 443 | HTTPS | Web traffic (encrypted) |
| 3389 | RDP | Remote Desktop Protocol |

---

## IP Addressing

### IPv4
- 32-bit address, written as 4 octets: 192.168.1.1
- Total possible addresses: ~4.3 billion

### Private IP ranges (RFC 1918 — not routable on internet)
| Range | CIDR | Used for |
|---|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | Large enterprise |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | Medium networks |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | Home and small office |

### IPv6
- 128-bit address, written in hex: 2001:0db8:85a3::8a2e:0370:7334
- Solves IPv4 exhaustion — effectively unlimited addresses
- No more NAT needed

---

## Subnetting — Quick Reference

| CIDR | Subnet mask | Hosts per subnet |
|---|---|---|
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |
| /29 | 255.255.255.248 | 6 |
| /30 | 255.255.255.252 | 2 |

**Formula:** Hosts = 2^(32 - CIDR) - 2 (subtract 2 for network and broadcast)

---

## DNS Record Types

| Record | Purpose | Example |
|---|---|---|
| A | IPv4 address for a domain | sandersps.ca → 192.168.1.1 |
| AAAA | IPv6 address for a domain | sandersps.ca → 2001:db8::1 |
| CNAME | Alias pointing to another domain | www → sandersps.ca |
| MX | Mail server for a domain | sandersps.ca → mail.google.com |
| PTR | Reverse lookup — IP to domain | 1.1.168.192 → sandersps.ca |
| TXT | Text records — used for SPF, DKIM | Spam prevention |
| NS | Name servers for a domain | Who manages the DNS |

---

## DHCP — DORA Process

1. **Discover** — Client broadcasts: "I need an IP address"
2. **Offer** — Server responds: "Here, take 192.168.1.50"
3. **Request** — Client accepts: "I'll take 192.168.1.50"
4. **Acknowledge** — Server confirms: "It's yours for 24 hours"

---

## My notes and questions

*Add your own notes here as you study — things you found confusing, things to remember, your own examples.*

---
