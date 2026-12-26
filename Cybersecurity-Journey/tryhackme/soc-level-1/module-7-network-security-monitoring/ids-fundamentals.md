# TryHackMe — IDS Fundamentals

**Path:** SOC Level 1 — Module 7: Network Security Monitoring
**Date completed:** [12/08/2026]
**Room link:** [add room url]

> 🔁 **Repeat topic:** I covered IDS in Cyber Security 101 — see `tryhackme/cyber-security-101/ids-fundamentals.md`. This writeup focuses on what the SOC L1 version adds: the firewall-vs-IDS gap, hybrid IDS, the three Snort modes, Snort's file layout, and how a rule is built.

---

## 🎯 What I Learned

- Why a firewall alone isn't enough, and where an IDS fits
- IDS deployment modes (HIDS vs NIDS) and detection modes (signature, anomaly, hybrid)
- Snort: what it is and its three modes (sniffer, packet logger, NIDS)
- Where Snort keeps its config and rules, and what `snort.lua` does
- How to read the anatomy of a Snort rule

## 🧠 In My Own Words

### Why an IDS exists

A **firewall** checks a connection when it's being made and blocks it if it breaks the rules. But an attacker can get through with a legitimate-looking connection and then do damage inside. So we need something watching what happens *after* the gate.

**Analogy:** the firewall is the gatekeeper; the IDS is the surveillance cameras inside the building. It watches traffic, and on a detection it **alerts** the admins. An IDS **does not act** — it only notifies. (Blocking is what an IPS does.)

### Deployment modes

| Type | What it does | Pros | Cons |
|---|---|---|---|
| **HIDS** (Host) | Installed on each host, watches only that host | Deep visibility into the host | Resource-heavy, hard to manage at scale |
| **NIDS** (Network) | Watches traffic for the whole network | Centralised view of all hosts | Sees only what's passed to its sensor |

### Detection modes

- **Signature-based** — matches known attack patterns (signatures). Fast and accurate for known threats, but **blind to zero-days**. The stronger the signature database, the better. Good for covering a small threat surface.
- **Anomaly-based** — learns a **baseline** of normal behaviour and flags deviations. **Can catch zero-days**, but produces many **false positives** (legit programs sometimes behave unusually). Tuning the baseline manually reduces noise. Higher processing overhead.
- **Hybrid** — combines both: use signatures for known threats and anomaly detection for new ones.

### Snort

**Snort** is a widely used open-source IDS, developed in **1998**. Detections are defined in **rule files**. Built-in rules cover lots of known malicious traffic, but I can also **write custom rules** and **disable built-in rules** that aren't useful for my network.

**Three modes:**

| Mode | What it does | Use case |
|---|---|---|
| **Packet sniffer** | Reads and displays packets, no analysis | Network team diagnosing performance problems |
| **Packet logging** | Logs traffic (PCAP) plus detections for later | Forensics / root cause analysis after an attack |
| **NIDS** | Applies rules to live traffic and alerts on matches | Proactive threat monitoring (the main IDS use) |

**Promiscuous mode:** by default Snort only sees traffic meant for its own host. To monitor the whole network, the interface must be in promiscuous mode.

### Snort files

- Config and rules live in a directory like `/etc/snort` (in Snort 3 the location varies; a source build often uses `/usr/local/etc/snort`).
- Load a config with the **`-c`** flag and its path.
- The key file is **`snort.lua`**: which rule files are enabled, which network range to monitor, and other settings.
- Rule files are in the **`rules`** folder.

### Anatomy of a Snort rule

Example from the room (ping detection):

```
alert icmp any any -> $HOME_NET any (msg:"Ping Detected"; sid:10001; rev:1;)
```

| Part | Value | Meaning |
|---|---|---|
| **Action** | `alert` | What to do on a match |
| **Protocol** | `icmp` | Traffic type |
| **Source IP / port** | `any any` | Any origin |
| **Destination IP** | `$HOME_NET` | Variable for my network range, defined in the config |
| **Destination port** | `any` | Any port |
| **msg** | "Ping Detected" | Text shown in the alert |
| **sid** | `10001` | Unique signature ID |
| **rev** | `1` | Revision number, bumped when the rule changes |

**Reading it:** "Alert when any ICMP packet from anywhere reaches my network, and label it *Ping Detected*."

## 🛠️ Key Terms Introduced

- IDS, HIDS, NIDS
- Signature-based, anomaly-based, hybrid detection
- Baseline, false positive, zero-day
- Snort, `snort.lua`, `-c` flag
- Packet sniffer / packet logging / NIDS modes
- Promiscuous mode
- `$HOME_NET`, `sid`, `rev`, `msg`

## ❓ Questions I Had / Things to Revisit

- Difference between an IDS and an **IPS** in practice (detect vs block) and when each is placed inline
- How to tune an anomaly-based IDS to cut false positives
- Writing my own rules beyond ICMP (ports, content matching, thresholds) — the Snort room is next
- Where to place a NIDS sensor (TAP/SPAN) to see the right traffic — links to Network Security Essentials

## ✅ Self-Check

Could I explain this without notes?
- Firewall vs IDS, HIDS vs NIDS → **Yes**
- Signature vs anomaly vs hybrid trade-offs → **Yes**
- Three Snort modes and when to use each → **Yes**
- Reading each field of a Snort rule → **Yes**, but I need practice *writing* rules

---

*This reinforces the CS101 IDS room and gives the SOC L1 context: firewalls log connection attempts, the IDS catches what slips past. Now ready to write real rules in Snort.*
