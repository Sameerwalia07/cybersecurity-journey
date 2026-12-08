# TryHackMe — Wireshark: The Basics (SOC Level 1)

**Path:** SOC Level 1 — Module 6: Network Traffic Analysis
**Date completed:** [02/08/2026]
**Room link:** [add room url]

> **Note:** I covered Wireshark basics earlier in Cyber Security 101 —
> see `../../cyber-security-101/wireshark-the-basics.md` for that
> writeup. This SOC Level 1 version goes considerably deeper into packet
> layer breakdown, navigation features, Expert Info, and filtering
> workflows, so this writeup focuses on that added depth.

---

## 🎯 What's New / Deeper This Time

- Wireshark's actual use cases and its limits (it's not an IDS)
- Full breakdown of the 7 packet detail layers, mapped to OSI
- Packet navigation tools: Go to Packet, Find, Mark, Comment, Export
- Expert Info severities and categories
- A much deeper filtering workflow: Apply as Filter, Conversation Filter,
  Colourise Conversation, Prepare as Filter, Apply as Column, Follow Stream
- Concrete filter syntax for protocol/port/IP filtering

## 🧠 In My Own Words

### What Wireshark Is (and Isn't)

Wireshark is an open-source, cross-platform tool for sniffing live traffic
and inspecting packet captures (PCAPs). Key use cases:
- Detecting/troubleshooting network problems (congestion, load failures)
- Detecting security anomalies (rogue hosts, abnormal port usage,
  suspicious traffic)
- Investigating protocol details (response codes, payload data)

**Important limitation:** Wireshark is **not an IDS** — it only reads and
displays packets, it doesn't detect anomalies automatically or modify
traffic. Spotting something suspicious depends entirely on the **analyst's
own knowledge and investigation skill**.

### GUI Overview (quick recap)

Toolbar, Display Filter Bar, Recent Files, Capture Filter/Interfaces, and
Status Bar make up the main window, with the Packet List, Packet Details,
and Packet Bytes panes underneath for investigating a selected packet.

**New details this time:**
- **Two colouring rule types:** temporary (session-only, via right-click
  or Conversation Filter) vs permanent (saved to the profile, via View →
  Coloring Rules)
- **Traffic sniffing controls:** blue shark = start, red = stop, green =
  restart capture
- **Merging PCAPs:** File → Merge combines two capture files into one
  (must save the merged result before continuing to work on it)
- **File details:** Statistics → Capture File Properties shows hash,
  capture time, comments, interface, and stats — useful for identifying/
  classifying multiple capture files

### The 7 Packet Detail Layers (mapped to OSI)

| Layer in Wireshark | OSI Layer | Shows |
|---|---|---|
| Frame | Physical | Frame/packet number and physical layer details |
| Source [MAC] | Data Link | Source/destination MAC addresses |
| Source [IP] | Network | Source/destination IPv4 addresses |
| Protocol | Transport | TCP/UDP details, source/destination ports |
| Protocol Errors | Transport (cont.) | TCP segments needing reassembly |
| Application Protocol | Application | Protocol-specific details (HTTP, FTP, SMB) |
| Application Data | Application (cont.) | The actual application-specific data/payload |

This directly connects back to Network Traffic Basics — this is exactly
the layer-by-layer visibility that room described, now seen concretely in
Wireshark's own packet details pane.

### Packet Navigation Tools

- **Packet Numbers** — every packet gets a unique number, making it easy
  to reference and return to specific points in large captures
- **Go to Packet** — jump directly to a specific packet number, or find the
  next packet within a specific conversation
- **Find Packets** — search by **Display filter, Hex, String, or Regex**
  (String/Regex most common); crucially, you must search in the **correct
  pane** (Packet List, Details, or Bytes) matching where the target info
  actually lives, or the search won't find it even if the data exists
- **Mark Packets** — flags a packet in black for attention; **lost when the
  file is closed** (session-only)
- **Packet Comments** — similar to marking, but **persists within the
  capture file** until manually removed — better for leaving notes for
  other analysts
- **Export Packets** — save a specific subset of packets out, useful for
  sharing only the relevant/suspicious portion of a large capture
- **Export Objects (Files)** — extracts actual transferred files directly
  from supported protocol streams (**DICOM, HTTP, IMF, SMB, TFTP**) — very
  useful for pulling a suspicious downloaded file straight out of a
  capture
- **Time Display Format** — defaults to "Seconds Since Beginning of
  Capture"; switching to **UTC Time Display Format** is common practice
  for clearer analysis

### Expert Info

Wireshark flags suggested anomalies (not guaranteed — false positives/
negatives possible) in three severities:

| Severity | Colour | Meaning |
|---|---|---|
| Chat | Blue | Normal workflow info |
| Note | Cyan | Notable events (e.g. app error codes) |
| Warn | Yellow | Unusual errors/problem statements |
| Error | Red | Problems like malformed packets |

Common info groups: **Checksum** (errors), **Comment** (packet comment
detected), **Deprecated** (deprecated protocol use), **Malformed**
(malformed packet detected). Viewable via Analyse → Expert Information.

### Filtering — The Full Workflow

Beyond typing filters manually, Wireshark's GUI supports building filters
by clicking — **"If you can click on it, you can filter and copy it."**

- **Apply as Filter** — right-click a field → instantly filters to just
  that value
- **Conversation Filter** — filters to show only packets belonging to a
  full conversation (matching IP + port pair), not just a single field
  match
- **Colourise Conversation** — like Conversation Filter, but **highlights**
  linked packets instead of filtering the view down, without affecting
  previously applied colour rules (reversible via "Reset Colourisation")
- **Prepare as Filter** — builds the filter query in the display bar
  **without executing it yet**, letting you combine it with AND/OR before
  pressing enter
- **Apply as Column** — adds a specific field as its own visible column in
  the Packet List pane, useful for scanning a value's pattern across many
  packets at once
- **Follow Stream** (TCP/UDP/HTTP) — reconstructs a full conversation at
  the **application level**, showing raw exchanged data (potentially
  including plaintext usernames/passwords if unencrypted). Server packets
  shown in blue, client packets in red

### Filter Syntax Reference

**By protocol name:**
```
http
arp
dhcp
ftp
smtp
```

**By port number:**
```
tcp.port == 80
udp.port == 53
```

**By IP address:**
```
ip.addr == 192.168.1.2
```

## 🛠️ Key Terms Introduced (new this time)

- 7-layer packet detail breakdown (Frame → Application Data)
- Expert Info severities (Chat/Note/Warn/Error)
- Export Objects (protocol-specific file extraction)
- Prepare as Filter vs Apply as Filter
- Conversation Filter vs Colourise Conversation

## ❓ Questions I Had / Things to Revisit

- Want to actually practice Export Objects on an HTTP stream to pull out a
  real file from a sample capture
- Want to build muscle memory for reading the 7-layer breakdown quickly —
  this feels like something that needs repeated exposure to get fast at
- Curious how often Expert Info's flagged issues turn out to be genuine
  findings vs noise in a real environment

## ✅ Self-Check

Could I explain this to someone else without notes? **Yes** — I can walk
through the 7-layer packet breakdown, the navigation tools, Expert Info
severities, and the full filtering workflow (Apply/Prepare/Conversation/
Column/Follow Stream) confidently.

---

*This is a much richer pass than the Cyber Security 101 version — the
7-layer breakdown especially ties directly back to Network Traffic Basics'
"what's visible at each OSI layer" discussion, and Export Objects feels
like a genuinely powerful feature I want to practice on a real malicious
capture soon.*
