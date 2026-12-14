# TryHackMe — NetworkMiner

**Path:** SOC Level 1 — Module 6: Network Traffic Analysis
**Date completed:** [07/08/2026]
**Room link:** [add room url]

---

## 🎯 What I Learned

- What NetworkMiner is and how it complements (not replaces) Wireshark
- Its core capabilities: sniffing, parsing, protocol/OS ID, file
  extraction, credential grabbing, keyword parsing
- Pros/cons compared directly to Wireshark
- A full tour of NetworkMiner's tabs: Hosts, Sessions, DNS, Credentials,
  Files, Images, Parameters, Keywords, Messages, Anomalies
- Key version differences between v1.6 and v2.7

## 🧠 In My Own Words

**NetworkMiner** is an open-source **Network Forensic Analysis Tool
(NFAT)**, usable two ways: as a passive sniffer (fingerprinting hosts/
sessions/ports without sending traffic), or as a **PCAP parser** that
reassembles files/certificates from captured traffic for offline analysis.

In forensics, NetworkMiner's value is giving **fast, useful hints** on
where to start an investigation:
- Host context (IP, MAC, hostname, OS)
- Potential attack indicators (traffic spikes, port scans)
- Tools/toolkits used in an attack (e.g. Nmap)

**Supported data types:** Live Traffic, Traffic Captures, Log Files.

### NetworkMiner's Core Capabilities

| Capability | Description |
|---|---|
| Traffic sniffing | Intercepts/collects/logs live packets |
| Parsing PCAP files | Shows detailed packet content from a capture |
| Protocol analysis | Identifies protocols used in the traffic |
| OS fingerprinting | Identifies OS via **Satori** and **p0f** databases |
| File extraction | Pulls images, HTML files, emails directly from the PCAP |
| Credential grabbing | Extracts credentials found in the traffic |
| Cleartext keyword parsing | Extracts plaintext keywords/strings |

*(This room uses the Free edition — Professional adds more features.)*

### Operating Modes

- **Sniffer Mode** — technically available (Windows only), but **not
  recommended as a primary sniffer** — less reliable than dedicated tools
  like Wireshark/tcpdump
- **Packet Parsing/Processing** — the actual recommended use: quickly
  overview a capture and grab the **"low hanging fruit"** before a deeper
  Wireshark investigation

### Pros and Cons

**Pros:** OS fingerprinting, easy file extraction, credential grabbing,
cleartext keyword parsing, strong overall overview

**Cons:** not useful for active sniffing, struggles with large PCAPs,
limited filtering, not built for manual packet-level investigation

### NetworkMiner vs Wireshark — Direct Comparison

| Feature | NetworkMiner | Wireshark |
|---|---|---|
| Purpose | Quick overview, mapping, extraction | In-depth analysis |
| OS Fingerprinting | ✅ | ❌ |
| Parameter/Keyword Discovery | ✅ | Manual |
| Filtering Options | Limited | ✅ Extensive |
| Protocol Analysis | ❌ | ✅ |
| Payload Analysis | ❌ | ✅ |
| Statistical Analysis | ❌ | ✅ |
| Host Categorisation | ✅ | ❌ |

**Best practice workflow:** capture traffic for offline analysis → quick
overview with **NetworkMiner** → deep dive with **Wireshark**. They're
complementary tools, not competitors.

### Interface Tour

**Hosts tab** — identified hosts with IP, MAC, OS type, open ports, sent/
received packets, sessions, and details. OS fingerprinting via Satori/p0f;
MAC vendor lookup via the mac-ages database.

**Sessions tab** — detected sessions: frame number, client/server address,
ports, protocol, start time. Filter bar supports **ExactPhrase, AllWords,
AnyWord, RegExp** search types.

**DNS tab** — DNS queries: frame, timestamp, client/server, ports, TTL,
DNS time, transaction ID/type, query/answer. (Alexa Top 1M lookup is
premium-only.)

**Credentials tab** — extracted credentials/hashes: **Kerberos hashes,
NTLM hashes, RDP cookies, HTTP cookies/requests, IMAP, FTP, SMTP, MS SQL**.
Extracted hashes can be cracked afterward with **Hashcat** or **John the
Ripper**.

**Files tab** — extracted files: frame, filename, extension, size, source/
destination, protocol, timestamp, reconstructed path. Right-click to open
files/folders directly.

**Images tab** — extracted images specifically, viewable/zoomable directly
in the tool.

**Parameters tab** — extracted parameters (name, value, frame, hosts,
ports, timestamp) — useful for spotting form data or URL parameters across
a whole capture at once.

**Keywords tab** — searches all data in the capture for specified
keywords, showing frame, timestamp, keyword, context, hosts, ports.
**Important quirk:** after adding/changing keywords, you must **reload the
case files** for the search to take effect.

**Messages tab** — extracted emails/chats/messages: frame, hosts,
protocol, sender/receiver, timestamp, size — plus attachments/attributes
viewable on a selected message via the built-in viewer.

**Anomalies tab** — flags detected anomalies. NetworkMiner isn't an IDS,
but has built-in detections for things like **EternalBlue exploit
attempts** and **spoofing attempts**.

### Version Differences (v1.6 vs v2.7)

| Feature | v1.6 | v2.7 |
|---|---|---|
| MAC address correlation (conflict detection) | ❌ | ✅ |
| Frame processing tab | ✅ | ❌ (removed) |
| Extensive parameter processing | Limited | ✅ Expanded |
| Unified cleartext data tab | ✅ (but can't match to specific packets) | ❌ (removed) |

**Practical takeaway:** newer isn't strictly "better" for every use case —
v1.6's unified cleartext tab, for instance, was actually removed in v2.7,
so knowing both versions' quirks matters when working with different lab
setups or downloaded tool versions.

## 🛠️ Key Terms Introduced

- NFAT (Network Forensic Analysis Tool)
- Satori, p0f (OS fingerprinting engines)
- ExactPhrase/AllWords/AnyWord/RegExp (Sessions search modes)
- mac-ages database (MAC vendor lookup)

## ❓ Questions I Had / Things to Revisit

- Want to run NetworkMiner and Wireshark side-by-side on the same PCAP to
  directly compare what each surfaces first
- Curious how reliable the EternalBlue/spoofing anomaly detections
  actually are in practice — want to test against a known-malicious sample
- Want to practice the Credentials tab workflow end-to-end: extract a
  hash, then actually crack it with Hashcat or John the Ripper

## ✅ Self-Check

Could I explain this to someone else without notes? **Yes** — I can
explain NetworkMiner's role relative to Wireshark, walk through its main
tabs, and describe the key version differences confidently.

---

*This completes the toolkit picture nicely: NetworkMiner for the fast
first pass (hosts, files, credentials, keywords), Wireshark for the deep
packet-level dig once something specific needs investigating. Exactly the
"triage tool → investigation tool" pairing that mirrors the SOC alert
triage → deep investigation workflow from earlier modules.*
