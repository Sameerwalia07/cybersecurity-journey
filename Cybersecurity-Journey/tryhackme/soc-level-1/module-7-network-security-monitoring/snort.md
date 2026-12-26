# TryHackMe — Snort

**Path:** SOC Level 1 — Module 7: Network Security Monitoring
**Date completed:** [13/08/2026]
**Room link:** [add room url]

> 🔁 Builds on `ids-fundamentals.md` (same folder), which covered the Snort basics: its three modes, the rule anatomy and `snort.lua`. This room goes hands-on: command-line flags, reading PCAPs, config files and writing rules.

---

## 🎯 What I Learned

- IDS vs IPS, and the types of each (NIDS, HIDS, NIPS, NBA, WIPS, HIPS)
- The three detection/prevention techniques: signature, behaviour, policy
- Snort's capabilities and components
- Running Snort in sniffer, logger, IDS/IPS and PCAP-investigation modes, and the flags for each
- The main sections of `snort.conf` and what `local.rules` is for
- Rule header structure (action, protocol, IPs, ports, direction) and rule options (general, payload, non-payload)

## 🧠 In My Own Words

### IDS vs IPS

| | **IDS** | **IPS** |
|---|---|---|
| Nature | Passive monitoring | Active protection |
| On detection | Generates an **alert**, needs a human to act | **Blocks/terminates** the event itself |

**IDS types:** NIDS (whole subnet) and HIDS (one endpoint).

**IPS types:**
- **NIPS** — network-wide, signature-based, terminates the connection
- **Behaviour-based (NBA)** — needs a **baselining/training period** to learn "normal". Better against new threats, but if there's a breach *during* training, the baseline is poisoned
- **WIPS** — wireless networks
- **HIPS** — one host; like HIDS but it stops the threat

**Techniques:** *Signature-based* (known patterns), *behaviour-based* (deviation from normal, catches unknowns), *policy-based* (activity vs security policy, catches violations).

### Snort

An open-source, rule-based NIDS/NIPS, developed by Martin Roesch, now maintained with the Cisco Talos team. **Snort is passive (IDS) by default**; inline mode must be turned on for IPS.

**Capabilities:** live traffic analysis, attack/probe detection, packet logging, protocol analysis, real-time alerting, modules/plugins, pre-processors, cross-platform.

**Main components:**
1. **Packet Decoder** — collects packets and prepares them
2. **Pre-processors** — arrange/modify packets for the detection engine
3. **Detection Engine** — applies the rules (the core)
4. **Logging and Alerting**
5. **Outputs and Plugins** — e.g. alerts to syslog/MySQL

### First steps

| Flag | Meaning |
|---|---|
| `-V` | Show version |
| `-c` | Specify config file |
| `-T` | Test the config (self-test) |
| `-q` | Quiet mode (no banner) |

```
snort -V
sudo snort -c /etc/snort/snort.conf -T
```

Only **one** config file can be used at runtime.

### Mode 1: Sniffer

| Flag | Shows |
|---|---|
| `-v` | Verbose TCP/IP headers |
| `-d` | Packet data (payload) |
| `-e` | Link-layer headers |
| `-X` | Full packet in HEX |
| `-i` | Pick an interface (e.g. `-i eth0`) |

Flags can be combined: `snort -v`, `-vd`, `-de`, `-v -d -e`, `-X`.

### Mode 2: Packet logger

| Flag | Meaning |
|---|---|
| `-l` | Log directory (default `/var/log/snort`) |
| `-K ASCII` | Log in ASCII format |
| `-r` | Read a log back |
| `-n` | Stop after N packets |

```
sudo snort -dev -l .          # log to the current directory
sudo snort -dev -K ASCII
sudo snort -r logname.log -X
sudo snort -r logname.log icmp
sudo snort -r logname.log 'udp and port 53'    # BPF filters work with -r
snort -dvr logname.log -n 10
```

**File ownership gotcha:** running with `sudo` makes **root** own the logs. Either read them with `sudo`, or change ownership: `sudo chown username -R directory`.

### Mode 3: IDS/IPS (rules)

| Flag | Meaning |
|---|---|
| `-c` | Config file |
| `-T` | Test config |
| `-N` | Disable logging |
| `-D` | Background (daemon) mode, for automation, only once the config is stable |
| `-A` | Alert mode |

**Alert modes (`-A`):**

| Mode | Behaviour |
|---|---|
| `console` | Fast-style alerts printed to the console |
| `cmg` | Basic header details + payload in hex and text |
| `fast` | Message, timestamp, src/dst IP and ports (written to the alert file, **no** console output) |
| `full` | All alert info (default for `-A`, **no** console output) |
| `none` | No alert file, but traffic is still logged in binary |

**IPS mode:** `-Q --daq afpacket` with `-i eth0:eth1` (two interfaces joined inline). It can also be set in the config file.

### Mode 4: Investigating PCAPs

| Flag | Meaning |
|---|---|
| `-r` / `--pcap-single=` | Read one pcap |
| `--pcap-list=""` | Read several pcaps (space-separated) |
| `--pcap-show` | Show each pcap's name during processing |

```
snort -r icmp-test.pcap     # overview and stats only
sudo snort -c /etc/snort/snort.conf -q --pcap-list="icmp-test.pcap http2.pcap" -A console -n 10
sudo snort -c /etc/snort/snort.conf -q --pcap-list="icmp-test.pcap http2.pcap" -A console --pcap-show
```

**Why this is useful:** running a pcap *with my rules and config* speeds up investigation by flagging known patterns, instead of reading every packet by hand.

### Config and rules files

- **`snort.conf`** — main config (all-in-one, long, so edit carefully; never overwrite a working one)
- **`local.rules`** — my own custom rules

**Rule types:**
- **Community** — free, no registration (GPLv2)
- **Registered** — free with registration, 30-day delay
- **Subscriber (paid)** — main ruleset, updated Tuesdays and Thursdays

**Key sections of `snort.conf`:**

| Step | Purpose | Key tags |
|---|---|---|
| #1 Network variables | Scope of detection and rule paths | `HOME_NET` (what I protect), `EXTERNAL_NET` (`any` or `!$HOME_NET`), `RULE_PATH` |
| #2 Decoder | IPS mode settings | `config daq` (e.g. `afpacket`), `config daq_mode` (`inline`), `config logdir` |
| #6 Output plugins | Logging/alert formats | |
| #7 Customise ruleset | Which rule files load | `include $RULE_PATH/local.rules` |

`#` comments a line out, so remove it to **activate** a line.

**DAQ modules (6):** `pcap` (default, sniffer), `afpacket` (inline/IPS), `ipq` and `nfq` (Linux inline), `ipfw` (BSD inline), `dump` (testing).

### Writing rules

Header + (optional) options. **A rule can't work without a header**, but real detection of sophisticated attacks needs options.

**Actions:**

| Action | Effect |
|---|---|
| `alert` | Alert and log (IDS) |
| `log` | Log only |
| `drop` | Block and log |
| `reject` | Block, log and terminate the session (IPS) |

**Protocols:** Snort 2 only supports `ip`, `tcp`, `udp`, `icmp`. To detect FTP, use TCP port 21, not an `ftp` keyword.

**IP and port filtering patterns:**

```
alert icmp 192.168.1.56 any <> any any (msg:"..."; sid:100001; rev:1;)      # one IP
alert icmp 192.168.1.0/24 any <> any any (...)                              # range
alert icmp [192.168.1.0/24, 10.1.1.0/24] any <> any any (...)               # multiple ranges
alert icmp !192.168.1.0/24 any <> any any (...)                             # negation
alert tcp any any <> any 21 (...)                                           # single port
alert tcp any any <> any !21 (...)                                          # exclude a port
alert tcp any any <> any 1:1024 (...)                                       # range 1-1024
alert tcp any any <> any :1024 (...)                                        # up to 1024
alert tcp any any <> any 1025: (...)                                        # 1025 and above
alert tcp any any <> any [21,23] (...)                                      # specific ports
```

**Direction:** `->` source to destination; `<>` bidirectional. There is **no `<-`**.

### Rule options

**General:**
- **msg** — one-line description shown in the alert
- **sid** — unique ID. `<100` reserved, `100–999,999` shipped with Snort, **`>=1,000,000` user-created**
- **reference** — extra info, e.g. a CVE ID (`reference:cve,CVE-XXXX;`)
- **rev** — revision count (no automatic history, so keep my own)

**Payload options:**
- **content** — match payload by ASCII or HEX (`"GET"` = `"|47 45 54|"`), **case-sensitive**, can be used multiple times
- **nocase** — ignore case
- **fast_pattern** — which content match is checked first, for speed. Required when using multiple `content` options; once per rule

**Non-payload options:**
- **id** — IP ID field
- **flags** — TCP flags: `F` FIN, `S` SYN, `R` RST, `P` PSH, `A` ACK, `U` URG
- **dsize** — payload size (`dsize:>100`, `dsize:100<>300`)
- **sameip** — source and destination IP are identical

```
alert tcp any any <> any 80 (msg:"GET Request Found"; content:"GET"; nocase; sid:1000001; rev:1;)
alert tcp any any <> any any (msg:"FLAG TEST"; flags:S; sid:1000002; rev:1;)
alert ip any any <> any any (msg:"SAME-IP TEST"; sameip; sid:1000003; rev:1;)
```

> ⚠️ **Note on SIDs:** the room's examples use `sid:100001`, which is in the "shipped with Snort" range, while the text says user rules should be `>=1,000,000`. I used `1000001+` in my own examples above. (The room text also says "100.000.000", which looks like a typo for 1,000,000.)

## 🛠️ Key Terms Introduced

- IPS, NBA, WIPS, HIPS, baselining
- Policy-based detection
- Packet decoder, pre-processor, detection engine
- DAQ (Data Acquisition) modules, `afpacket`, inline mode
- `snort.conf`, `local.rules`, `HOME_NET`, `EXTERNAL_NET`
- Community / Registered / Subscriber rules
- BPF (Berkeley Packet Filter)
- Rule header, rule options, negation `!`, `fast_pattern`

## ❓ Questions I Had / Things to Revisit

- Practise writing rules for real attacks: Nmap SYN scans (`flags:S`), FTP brute force, HTTP `GET`/`POST` content, ICMP tunnelling (`dsize`)
- How `threshold`/`detection_filter` handle noisy rules (not covered here)
- Snort 2 vs Snort 3 differences (`snort.conf` vs `snort.lua`, config path)
- How to safely test an IPS `drop`/`reject` rule before using it on a live network
- Try Snort on a PCAP from my CyberDefenders/Wireshark practice

## ✅ Self-Check

Could I explain this without notes?
- IDS vs IPS and types → **Yes**
- Sniffer / logger / IDS / PCAP flags → **Mostly** (I should drill the `-A` modes and `-r` filters)
- Rule header and direction operators → **Yes**
- General vs payload vs non-payload options → **Yes**, but need hands-on rule writing
- `snort.conf` sections → **Yes**

---

*Snort ties together Module 7: Network Security Essentials told me where to place sensors, the detection rooms taught me what to look for (scans, exfiltration, MITM), and Snort is how I turn those indicators into rules. Next: practise writing rules against my own PCAPs.*
