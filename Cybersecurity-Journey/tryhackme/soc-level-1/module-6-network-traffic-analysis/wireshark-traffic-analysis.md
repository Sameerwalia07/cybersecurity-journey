# TryHackMe — Wireshark: Traffic Analysis

**Path:** SOC Level 1 — Module 6: Network Traffic Analysis
**Date completed:** [05/08/2026]
**Room link:** [add room url]

---

## 🎯 What I Learned

This room applies everything from the previous two Wireshark rooms to
real investigative scenarios: HTTP/user-agent analysis, detecting Nmap
scans, a full ARP spoofing (MITM) investigation walkthrough, host
identification via DHCP/NBNS/Kerberos, ICMP/DNS tunneling detection,
cleartext protocol analysis (FTP), Log4j exploitation traces, decrypting
HTTPS, credential hunting, and generating firewall rules directly from
Wireshark.

## 🧠 In My Own Words

### HTTP Analysis

HTTP is cleartext, request-response, client-server, and **not blocked by
default at the network perimeter** — making it essential to know for
detecting phishing pages, web attacks, data exfiltration, and C2 traffic.

**Useful filters:**
```
http                                    # all HTTP traffic
http2                                     # HTTP/2 traffic
http.request.method == "GET"                # GET requests
http.request.method == "POST"                 # POST requests
http.response.code == 200                       # successful responses
http.response.code == 401                         # unauthorized
http.response.code == 403                           # forbidden
http.response.code == 404                             # not found
http.user_agent contains "nmap"                          # scanner detection
http.request.uri contains "admin"                          # admin path probing
http.server contains "apache"                                 # server fingerprint
data-text-lines contains "keyword"                              # cleartext content search
```

### User Agent Analysis

The `user_agent` field is a useful anomaly signal, but **never rely on it
alone** — adversaries can spoof it convincingly. Things to look for:
- Different user agents from the **same host** in a short window
- Non-standard/custom user agent strings
- Subtle spelling differences ("Mozilla" vs "Mozlilla")
- Audit tool signatures: **Nmap, Nikto, Wfuzz, sqlmap**
- Payload data embedded directly in the user agent field

```
(http.user_agent contains "sqlmap") or (http.user_agent contains "Nmap") or (http.user_agent contains "Wfuzz") or (http.user_agent contains "Nikto")
```

### Detecting Nmap Scans via TCP Flags

**Key TCP flag filters:**
```
tcp.flags.syn == 1                              # SYN set
tcp.flags.ack == 1                                # ACK set
(tcp.flags.syn==1) and (tcp.flags.ack==1)           # SYN-ACK
tcp.flags.reset == 1                                  # RST set
tcp.flags.fin == 1                                      # FIN set
```

| Scan Type | Command | Behavior | Window Size |
|---|---|---|---|
| **TCP Connect** | `nmap -sT` | Completes full 3-way handshake; non-privileged users only | Usually >1024 bytes |
| **SYN Scan** | `nmap -sS` | Never completes handshake (sends RST after SYN-ACK); privileged users only | Usually ≤1024 bytes |
| **UDP Scan** | `nmap -sU` | No handshake; closed ports reply with ICMP Type 3 Code 3 (port unreachable) | — |

### ARP Poisoning / Spoofing (MITM) — Full Investigation Walkthrough

ARP works only on the local network, enables MAC-based communication, and
has **no authentication** — making it easy to abuse but also
pattern-recognizable once you know what to look for.

**Base filters:**
```
arp                                          # all ARP traffic
arp.opcode == 1                                # ARP requests
arp.opcode == 2                                  # ARP responses
arp.dst.hw_mac==00:00:00:00:00:00                  # ARP scanning detection
arp.duplicate-address-detected                       # possible poisoning
```

**Walkthrough of a real ARP MITM investigation (step by step):**
1. **IP-to-MAC match found:** MAC `...b4` announced IP `192.168.1.25` —
   noted as baseline
2. **Conflict spotted:** two different MACs (`50:78:b3:f3:cd:f4` and
   `...b4`) both claimed IP `192.168.1.1` (the likely gateway) —
   **possible ARP spoofing**
3. **Flooding pattern found:** MAC `...b4` sent multiple ARP requests
   across a whole IP range (`192.168.1.xxx`) — **possible ARP flooding**
4. **Final confirmation:** MAC `...b4` turned out to be the
   **destination of all HTTP traffic** meant for `192.168.1.12` — proving
   it was actively intercepting the victim's traffic

**Conclusion:** MAC `...b4` = attacker, `50:78:b3:f3:cd:f4` = real
gateway, `192.168.1.12` = victim being sniffed via MITM.

**Key lesson:** taking structured notes at each step (IP/MAC match →
conflict → flooding → traffic redirection) is what actually let the full
picture emerge — no single packet told the whole story alone.

### Identifying Hosts (Beyond IP-to-MAC)

Useful protocols for identifying real hosts/users on a network:

**DHCP:**
```
dhcp or bootp                          # all DHCP traffic
dhcp.option.dhcp == 3                    # DHCP Request (contains hostname)
dhcp.option.dhcp == 5                      # DHCP ACK (accepted)
dhcp.option.dhcp == 6                        # DHCP NAK (denied)
dhcp.option.hostname contains "keyword"        # hostname search
dhcp.option.domain_name contains "keyword"       # domain search
```

**NetBIOS (NBNS):**
```
nbns                              # all NBNS traffic
nbns.name contains "keyword"        # name/query search
```

**Kerberos** (Windows domain authentication):
```
kerberos                                              # all Kerberos traffic
kerberos.CNameString contains "keyword"                 # username search
kerberos.CNameString and !(kerberos.CNameString contains "$")  # exclude hostnames (which end in $)
kerberos.pvno == 5                                            # protocol version
kerberos.realm contains ".org"                                  # domain realm
```

### Tunneling Traffic — ICMP and DNS

Both ICMP and DNS are **trusted, everyday protocols** — exactly why
attackers abuse them to tunnel C2 traffic or exfiltrate data past
perimeter defenses.

**ICMP tunneling:**
- Signs: large volume of ICMP traffic, or unusually large payload sizes
  (normal ICMP is ~64 bytes)
- Filter: `data.len > 64 and icmp`

**DNS tunneling:**
- Attackers encode commands into subdomains (e.g.
  `encoded-commands.maliciousdomain.com`), sent as DNS queries to a C2
  server that decodes and responds
- Signs: abnormally long DNS query names, unusual query volume to one
  target, known tunneling tool patterns (dnscat, dns2tcp)
- Filter: `dns` (with `!mdns` to exclude local link device noise)

### Cleartext Protocol Analysis — FTP

FTP prioritizes simplicity over security, making it prone to MITM,
credential theft, phishing, malware planting, and exfiltration.

**Key filters:**
```
ftp                                        # all FTP traffic
ftp.response.code == 230                     # successful login
ftp.response.code == 530                       # login failed
ftp.request.command == "USER"                    # username submitted
ftp.request.command == "PASS"                      # password submitted
```

**Advanced detection patterns:**
```
ftp.response.code == 530                                          # brute-force signal: failed logins
(ftp.response.code == 530) and (ftp.response.arg contains "username")  # targeted username
(ftp.request.command == "PASS") and (ftp.request.arg == "password")      # password spray signal
```

### Log4j Exploitation Traces

Research-first approach: the Log4Shell attack starts with a **POST
request** and contains known cleartext patterns:
```
http.request.method == "POST"
(ip contains "jndi") or (ip contains "Exploit")
(frame contains "jndi") or (frame contains "Exploit")
(http.user_agent contains "$") or (http.user_agent contains "==")
```

### Decrypting HTTPS Traffic

HTTPS/TLS encryption hides URL and payload data by default. To decrypt:
- A **key log file (SSLKEYLOGFILE)** captures per-session SSL/TLS key
  pairs, generated automatically by supporting browsers (Chrome, Firefox)
  when an environment variable is configured **before** browsing —
  captured live, since keys can't be generated retroactively for an
  already-completed session
- Add the key log file via Edit → Preferences → Protocols → TLS

**Spotting the TLS handshake (mirrors the TCP 3-way handshake concept):**
```
tls.handshake.type == 1        # Client Hello
tls.handshake.type == 2          # Server Hello
```

### Bonus: Hunting Cleartext Credentials

Wireshark (v3.1+) has a built-in **Tools → Credentials** feature that
automatically extracts cleartext passwords from supported protocol
dissectors: **FTP, HTTP, IMAP, POP, SMTP**. It presents a clickable list
(packet number, protocol, username, extra info) — much faster than
manually scanning packet-by-packet. Still recommended to manually verify
rather than relying on it exclusively, since it only covers specific
protocols.

### Bonus: Actionable Results — Generating Firewall Rules

Wireshark can generate ready-to-implement firewall rules directly via
**Tools → Firewall ACL Rules**, supporting:
- Netfilter (iptables)
- Cisco IOS (standard/extended)
- IPFilter (ipfilter)
- IPFirewall (ipfw)
- Packet filter (pf)
- Windows Firewall (netsh)

This turns an investigation directly into an actionable defensive step —
genuinely useful for a SOC analyst who needs to move from "found the
malicious IP" to "here's a rule to block it" quickly.

## 🛠️ Key Terms Introduced

- TCP Connect Scan, SYN Scan, UDP Scan (Nmap detection patterns)
- ARP poisoning/spoofing, gratuitous ARP
- DHCP, NBNS, Kerberos (host/user identification)
- ICMP tunneling, DNS tunneling
- SSLKEYLOGFILE, TLS handshake (Client/Server Hello)
- Wireshark Credentials tool, Firewall ACL Rules generator

## ❓ Questions I Had / Things to Revisit

- Want to practice the full ARP MITM walkthrough myself on a sample
  capture, building the same kind of structured notes table
- Want to set up SSLKEYLOGFILE in my own browser and capture a real
  decrypted HTTPS session as practice
- Curious how often the Credentials tool actually gets used in real
  investigations vs manual stream-following

## ✅ Self-Check

Could I explain this to someone else without notes? **Yes** — I can
explain Nmap scan detection via TCP flags, walk through the ARP MITM
investigation logic, and describe ICMP/DNS tunneling detection
confidently. HTTPS decryption setup is the part I'd want more hands-on
practice with.

---

*This is the payoff room for the whole Wireshark series — Basics gave the
interface, Packet Operations gave the query language, and this room shows
exactly how those combine into a real investigation. The ARP MITM
walkthrough especially is a genuinely great template for how to build a
case step by step rather than trying to spot everything at once.*
