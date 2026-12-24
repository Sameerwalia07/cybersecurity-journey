# TryHackMe — Man-in-the-Middle Detection

**Path:** SOC Level 1 — Module 7: Network Security Monitoring
**Date completed:** [11/08/2026]
**Room link:** [add room url]

---

## 🎯 What I Learned

- What a Man-in-the-Middle (MITM) attack is and its two phases: interception, then manipulation/decryption
- The common MITM types: packet sniffing, session hijacking, SSL stripping, DNS spoofing, IP spoofing, rogue Wi-Fi access points
- Where MITM sits in the Cyber Kill Chain (Exploitation and Installation) and why catching it mid-intrusion is valuable
- How ARP spoofing works and the packet-level indicators that expose it
- How DNS spoofing works and why *multiple responses to one query* is the strongest indicator
- How SSL stripping works and what it looks like in traffic
- The Wireshark filters used to hunt each technique

## 🧠 In My Own Words

A **man-in-the-middle attack** is when an attacker secretly positions themselves between two parties (say, a user and a bank) so they can **read, and sometimes change, the traffic** passing between them. Neither side realises anything is wrong.

It happens in two steps:
1. **Interception** — getting into the path of the traffic (via ARP spoofing, DNS spoofing, IP spoofing, a fake Wi-Fi hotspot, etc.)
2. **Manipulation / decryption** — doing something with the traffic once it flows through the attacker: reading credentials, altering content, injecting malware, or stripping encryption.

### Types of MITM

| Type | What the attacker does |
|---|---|
| Packet sniffing | Passively captures traffic (very easy on unencrypted protocols) |
| Session hijacking | Steals a session token/cookie to take over a logged-in session |
| SSL stripping | Downgrades the victim's HTTPS connection to HTTP |
| DNS spoofing | Forges DNS answers so a domain resolves to the attacker's IP |
| IP spoofing | Forges source IPs to impersonate a trusted host |
| Rogue Wi-Fi AP | Runs a fake access point so victims connect straight through the attacker |

> ⚠️ **Accuracy note:** The room cites the **2017 Equifax breach** as a MITM example. As far as I know, the publicly documented cause was an **unpatched Apache Struts vulnerability (CVE-2017-5638)**, not a classic MITM. I should verify this against a primary source (e.g. the US GAO or House Oversight reports) before quoting it in an interview or on LinkedIn.

### Where MITM fits in the Cyber Kill Chain

- **Exploitation** — abusing the trust built into protocols like ARP and DNS to gain a foothold or capture credentials.
- **Installation** — injecting droppers or RATs into unencrypted downloads that pass through the attacker.

**Why this matters for the SOC:** if I detect MITM activity, the adversary is *already mid-intrusion*. There's still time to disrupt later stages of the chain (C2, actions on objectives) before real damage is done.

### ARP spoofing

**ARP** maps IP addresses to MAC addresses on a local network. It has no authentication, so anyone can lie.

The attacker sends forged ARP replies (`is-at`) claiming "the gateway's IP address is at **my** MAC". Victims update their ARP cache and start sending their traffic to the attacker, who forwards it on to the real gateway so nothing looks broken.

**Indicators to look for:**
- Duplicate MAC-to-IP mappings (one MAC claiming multiple IPs, or one IP with multiple MACs)
- **Multiple MAC addresses for the gateway IP**
- Unsolicited / **gratuitous** ARP replies (replies nobody asked for)
- Abnormal ARP volume (the attacker re-sends constantly to keep caches poisoned)
- Traffic being routed through an unusual MAC
- Probe/reply loops

**Wireshark filters:**
```
arp
arp.isgratuitous
arp.duplicate-address-detected
```

### DNS spoofing

The attacker (usually already on the LAN, often via ARP spoofing first) races the real DNS server with a **forged response**.

**Walkthrough:**
1. Victim browses to `my-real-bank.com` and sends a DNS query.
2. Attacker sees the query and instantly replies with the **attacker's IP**.
3. Victim caches the fake answer and connects to the attacker's server.
4. The real DNS response arrives later (or is ignored).

**Indicators:**
- **Multiple DNS responses to the same query** (the most reliable indicator: one from the real server, one forged)
- A response from an **unexpected source IP** (not the configured resolver)
- Very **short TTL** (roughly 1–30 seconds) so the attacker can change the answer quickly
- Unsolicited responses with no matching query

### SSL stripping

The attacker keeps an **HTTPS connection to the real server** but gives the victim plain **HTTP**. The victim thinks they're browsing normally, but everything is readable to the attacker.

**Indicators:**
- A request to port **443** followed by traffic on port **80** for the same domain
- Persistent **301/302 redirects pointing to HTTP**
- Certificate or handshake errors, self-signed certificates

## 📋 Summary Table

| Attack | Key indicator | Where to look |
|---|---|---|
| ARP spoofing | Two MACs claiming one IP, gratuitous replies | `arp.duplicate-address-detected`, `arp.isgratuitous` |
| DNS spoofing | Two answers to one query, odd source IP, tiny TTL | `dns` filter, compare responses per transaction ID |
| SSL stripping | 443 request then port-80 traffic, redirects to HTTP | `http`, `tcp.port == 80`, TLS handshake errors |

## 🛠️ Key Terms Introduced

- **MITM (Man-in-the-Middle)**
- **ARP spoofing / ARP poisoning**
- **Gratuitous ARP**
- **DNS spoofing / cache poisoning**
- **TTL (Time To Live)**
- **SSL stripping**
- **Session hijacking**
- **Rogue access point**
- **IP spoofing**

## ❓ Questions I Had / Things to Revisit

- The room focused on *detection*. I want to learn the **prevention** side too: **Dynamic ARP Inspection (DAI)** on switches, **DNSSEC**, **HSTS**, and certificate pinning.
- How do real SOCs alert on ARP spoofing automatically (IDS rules, switch port security, NDR tools)?
- How do I tell a legitimate gratuitous ARP (e.g. failover, DHCP) from a malicious one?
- Verify the Equifax claim against a primary source.

## ✅ Self-Check

Can I explain this to someone without notes?
- **MITM = interception + manipulation** → Yes
- **ARP spoofing indicators and filters** → Yes
- **DNS spoofing: why "multiple responses to one query" is the best indicator** → Yes
- **SSL stripping pattern (443 then 80)** → Yes
- **Prevention controls (DAI, DNSSEC, HSTS)** → Need to study

---

*This builds directly on Wireshark: Traffic Analysis (Module 6), where I walked through an ARP-based MITM capture. Now I know *why* those packets matter and where the attack sits in the Kill Chain. It also connects to Network Discovery Detection: spotting the attacker early (scans) and mid-intrusion (MITM) are both chances to break the chain.*
