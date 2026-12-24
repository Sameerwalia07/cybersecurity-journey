# TryHackMe — Data Exfiltration Detection

**Path:** SOC Level 1 — Module 7: Network Security Monitoring
**Date completed:** [10/08/2026]
**Room link:** [add room url]

---

## 🎯 What I Learned

- What data exfiltration is, why adversaries do it, and real threat actor
  examples
- The general phases of an exfiltration attack
- Detailed detection techniques for exfiltration via **DNS, FTP, HTTP,
  and ICMP**, using both Wireshark filters and Splunk queries

## 🧠 In My Own Words

**Data exfiltration** is the unauthorized transfer of data from an
organisation to an attacker-controlled destination — deliberate (insider)
or via malware/compromised credentials.

### Why Adversaries Exfiltrate Data

- **Financial gain** — selling stolen data (credit cards, personal
  records)
- **Espionage** — nation-states targeting IP/trade secrets
- **Ransomware & extortion** — "double extortion": steal data, then
  threaten to leak it
- **Disruption & sabotage** — reputational/operational damage via leaks
- **Persistence & reconnaissance** — using stolen data to plan future
  attacks

**Real threat actor examples:**
| Actor | Technique |
|---|---|
| APT29 (Cozy Bear) | HTTPS over legitimate domains |
| FIN7 | HTTP POST to C2 servers |
| Lunar Spider (Zloader) | Encrypted C2 channels, staged exfil |
| DarkSide Ransomware | Dual extortion: encrypt + exfil |
| APT10 (Cloud Hopper) | Cloud-to-cloud transfer via APIs |

**General exfiltration phases:** Discovery/Collection → Staging/
Compression (ZIP, RAR, base64, steganography) → Exfiltration Transport →
C2 Coordination.

**General triage focus for L1:** source host/user, destination, volume
transferred, process identity/command-line, correlated across proxy, DNS,
flow, host, and cloud logs.

---

## DNS Exfiltration (DNS Tunneling)

DNS is almost always allowed outbound and rarely filtered closely — an
ideal covert channel. Data gets encoded into subdomain labels or TXT
responses.

**Indicators of attack:**
- Many queries to a single external domain (high count vs baseline)
- Long subdomain/query names (>60-100 characters)
- High-entropy or Base32/64-like patterns in the query name
- Rare record types (TXT, NULL), large TXT responses
- Frequent NXDOMAIN responses, or oversized UDP/TCP DNS traffic
- Regular query intervals (beaconing)

**Wireshark investigation (`dns_exfil.pcap`):**
```
dns                              # all DNS traffic
dns.flags.response == 0            # queries with no response
dns && frame.len > 70                # suspiciously long queries
dns && dns.qry.name contains "<suspicious-domain>"  # narrow to the target domain
```
**Findings:** multiple internal hosts sending chunked data via encoded
subdomains, all to a single external domain — confirming DNS tunneling.

**Splunk investigation:**
```spl
index=data_exfil sourcetype=DNS_logs
index="data_exfil" sourcetype="DNS_logs" | stats count by src_ip
index="data_exfil" sourcetype="dns_logs" | stats count by query | sort -count
index="data_exfil" sourcetype="DNS_logs" | where len(query) > 30
```
**Key indicators confirmed:** high volume of unanswered DNS requests +
abnormally long query names.

---

## FTP Exfiltration

FTP is old, cleartext by default, and easily abused via compromised
credentials or misconfigured servers.

**Indicators of attack:**
- `USER`/`PASS` commands (cleartext credentials)
- Repeated/large `STOR` (upload) or `RETR` (download) commands
- Large data transfers to unusual external IPs, especially off-hours
- Passive mode (PASV) data connections on ephemeral ports with large
  payloads

**Wireshark investigation (`ftp-lab.pcap`):**
```
ftp || ftp-data                                           # isolate FTP control/data traffic
ftp.request.command == "USER" || ftp.request.command == "PASS"  # credential capture
ftp contains "STOR"                                          # upload activity
ftp contains "csv"                                              # suspicious file type search
ftp && frame.len > 90                                              # large payload transfers
```
**Findings:** a Guest account connection transferred sensitive CSV files
to a suspicious external IP — confirmed via **Follow → TCP Stream** on the
relevant packet.

---

## HTTP Exfiltration

HTTP blends easily with normal web traffic, making it a common
exfiltration channel.

**How adversaries use it:**
- **POST uploads** to external/attacker-controlled servers
- **GET requests with encoded data** in query strings (low-and-slow)
- Disguising exfil as uploads to legitimate CDNs/cloud services
- **Custom headers** (e.g. `X-Data: <base64>`) to bypass string-based DLP
- **Chunked/multipart transfers** splitting large payloads to dodge size
  thresholds
- **HTTPS/TLS tunneling** — hides payload entirely; needs TLS inspection
  or SNI/metadata analysis to catch

**Indicators of attack:**
- Unusually large POST requests to unexpected/low-reputation hosts
- Frequent small requests (beaconing) followed by a large upload
- Multi-request chunked transfers reconstructing one larger file

**Splunk investigation:**
```spl
index="data_exfil" sourcetype="http_logs"
index="data_exfil" sourcetype="http_logs" method=POST
index="data_exfil" sourcetype="http_logs" method=POST | stats count avg(bytes_sent) max(bytes_sent) min(bytes_sent) by domain | sort -count
index="data_exfil" sourcetype="http_logs" method=POST bytes_sent>600 | table _time src_ip uri domain dst_ip bytes_sent | sort -bytes_sent
```
**Findings:** one entry stood out with a large data volume sent to an
external domain — confirmed by correlating with the pcap.

**Wireshark investigation (`http_lab.pcap`):**
```
http                                                   # all HTTP traffic
http.request.method == "POST"                            # POST only
http.request.method == "POST" and frame.len > 500           # large POSTs
http.request.method == "POST" and frame.len > 750              # narrower still, less noise
```

---

## ICMP Exfiltration

ICMP is commonly allowed and less strictly inspected than TCP/UDP — data
gets encoded into echo request/reply payloads.

**Techniques:**
- Echo request (type 8)/reply (type 0) tunneling with base64/hex-encoded
  chunks
- Custom/uncommon ICMP types or codes to dodge signatures
- Fragmentation/reassembly of large payloads across multiple packets
- Encoding/encryption to disguise payload as random data

**Indicators of attack:**
- Persistent ICMP sessions to an external host with no legitimate
  monitoring reason
- Oversized ICMP payloads (normal pings are ~64-74 bytes total)
- High-entropy or base64/hex-looking payload content
- Regular timing/periodicity between packets
- Reassembled fragments from the same source/destination pair

**Wireshark investigation (`icmp_lab.pcap`):**
```
icmp                                        # all ICMP traffic
icmp.type == 8                                # Echo Requests only
icmp.type == 8 and frame.len > 100              # oversized pings — anything over ~100 bytes total is suspicious
```
**Key insight:** ICMP anomalies are often the easiest to catch — the
"normal" baseline (~74 bytes) is small and consistent, so any meaningfully
larger payload stands out immediately.

## 🛠️ Key Terms Introduced

- DNS tunneling, NXDOMAIN, TXT record abuse
- FTP PASV mode, STOR/RETR commands
- HTTP chunked/multipart exfil, SNI analysis
- ICMP echo tunneling, payload fragmentation

## ❓ Questions I Had / Things to Revisit

- Want to redo all four pcap investigations (DNS, FTP, HTTP, ICMP)
  hands-on myself rather than just reading the walkthrough
- Want to practice writing the equivalent Splunk queries myself from
  scratch, using `notes/siem-queries.md` as reference
- Curious how TLS/HTTPS exfiltration gets caught in practice when full
  decryption isn't available — is SNI/metadata analysis usually enough?

## ✅ Self-Check

Could I explain this to someone else without notes? **Yes** — I can
describe indicators of attack for all four exfiltration channels (DNS,
FTP, HTTP, ICMP) and the specific Wireshark/Splunk queries used to detect
each confidently.

---

*This is a fantastic complement to Network Security Essentials' incident
walkthrough — that room showed exfiltration as the final stage of a broader
attack chain, and this room gives the specific, channel-by-channel
detection techniques to actually catch it happening across four different
protocols.*
