# TryHackMe — Network Discovery Detection

**Path:** SOC Level 1 — Module 7: Network Security Monitoring
**Date completed:** [09/08/2026]
**Room link:** [https://tryhackme.com/room/networkdiscoverydetection]

---

## 🎯 What I Learned

- Why both attackers and defenders perform network discovery, and how to
  tell the difference
- External vs Internal scanning activity, mapped to MITRE ATT&CK phases
- Horizontal vs Vertical port scanning
- The mechanics of Ping Sweeps, TCP SYN Scans, and UDP Scans
- How to identify scanning patterns directly in firewall CSV logs

## 🧠 In My Own Words

Before attacking a network, an attacker needs to understand it — this is
**network discovery**, often one of the first and most common things a SOC
analyst observes.

### Attackers vs Defenders — Same Activity, Different Intent

**Attackers** perform discovery to find: what's accessible, what IPs/
ports/OS/services are running, and what vulnerable versions might be
exploitable — essentially hunting for an opening.

**Defenders** perform similar discovery to: maintain an asset inventory,
ensure no unnecessary ports/services are exposed, and confirm
vulnerabilities are patched — essentially **reducing the attack surface**.

**The core challenge:** attackers, defenders, researchers, and search
engine crawlers all perform similar-looking scanning. SOC teams handle
this by:
- **Allowlisting** known internal/benign external scanners
- **Integrating threat intelligence** to only flag scans from known
  malicious/suspicious sources
- Since that approach can miss real threats, some teams instead use threat
  intel to **raise alert severity** rather than gate alerting entirely,
  plus generic scanning-behavior use cases as a safety net

### External vs Internal Scanning

**External Scanning Activity:**
- Source IP = external, Destination = internal/organisation IP
- Maps to MITRE **Reconnaissance (TA0043)** — attacker has **no foothold
  yet**, just probing from outside
- **Lower severity** — early-stage activity
- Response: block the offending IP at the perimeter firewall (though
  attackers can return with a masked IP)

**Internal Scanning Activity:**
- Source AND destination = both internal/private IPs
- Maps to MITRE **Discovery (TA0007)** — attacker **already has a
  foothold** and is preparing for lateral movement
- **High severity** — this means the network is already compromised
- Response: **not just IP blocking** — requires escalation, incident
  response, deeper investigation, and root cause analysis

**Investigating scan logs practically:**
```bash
head firewall_export.csv                          # preview log structure
cut -d',' -f<column_number> firewall_export.csv      # extract specific columns
```
**Practical note:** since timestamps often contain commas themselves, the
actual column numbers need to be calculated carefully around that when
using `cut` with a comma delimiter.

### Types of Port Scanning

**Horizontal Scanning** — same **port**, across **multiple destination
IPs**, from one source. Used to find which hosts expose a specific
service.
*Real example: WannaCry ransomware scanned for open port 445 (SMB) across
many hosts to spread via the SMBv1 vulnerability.*
**Detect in logs:** same source IP, single destination port, many
destination IPs.

**Vertical Scanning** — same **destination IP**, across **multiple
ports**, from one source. Used to footprint a single valuable target and
find every exposed service on it.
*Example: an org with a single internet-facing server would likely see an
attacker vertical-scan that one server before attempting exploitation.*
**Detect in logs:** same source IP, same destination IP, many destination
ports.

*(Attackers sometimes combine both — a mixed horizontal+vertical scan.)*

### Scan Mechanics

**Ping Sweep** — sends ICMP packets to check which hosts are online (a
reply means the host is up). Simple, but easily blocked by modern security
controls, reducing its effectiveness today.

**TCP SYN Scan** — abuses the TCP 3-way handshake (SYN → SYN-ACK → ACK):
the scanner sends SYN, and a SYN-ACK reply confirms both that the host is
online **and** that specific port is open. This is **stealthy** and often
blends into normal traffic, making it harder to detect than a full
connection scan.

**UDP Scan** — sends an (often empty) UDP packet:
- **Closed port** → host replies with **ICMP port unreachable**
- **No response until timeout** → port is *presumed* open (not conclusive)
- **UDP reply received** → confirms the port is genuinely open (rare)

UDP scanning is **unreliable and slow**, since much of its logic depends on
waiting for a timeout rather than a definitive signal.

### Practical SOC Note on Internal Scans

Organisations often run their **own internal scans** for vulnerability
management and attack surface reduction. A SOC analyst should know these
scanners' source IPs, scan types, and schedules — and **exclude them** from
detection use cases to reduce noise, same principle as the allowlisting
approach discussed earlier.

## 🛠️ Key Terms Introduced

- Attack surface
- External vs Internal scanning (mapped to TA0043 Reconnaissance vs TA0007
  Discovery)
- Horizontal vs Vertical scanning
- Ping Sweep, TCP SYN Scan, UDP Scan

## ❓ Questions I Had / Things to Revisit

- Want to practice identifying horizontal vs vertical scans directly in a
  sample CSV log file using `cut`/`sort`/`uniq`, similar to the Network
  Security Essentials incident walkthrough
- Curious how threat intel feeds actually get integrated into a SIEM to
  automatically raise scan alert severity — what does that configuration
  look like?
- Want to look at a real WannaCry technical writeup to see the horizontal
  SMB scanning pattern in an actual capture

## ✅ Self-Check

Could I explain this to someone else without notes? **Yes** — I can
explain the difference between external/internal scanning, horizontal/
vertical scanning, and the three scan mechanics (ping sweep, SYN, UDP)
confidently, including how each would appear in logs.

---

*This connects directly to Network Security Essentials' port-scanning
scenario (Scenario 1) and to the Cyber Kill Chain's Reconnaissance/
Discovery phases — now I have the specific log patterns (horizontal vs
vertical) to actually recognise which type of scan is happening, not just
that "a scan is happening."*
