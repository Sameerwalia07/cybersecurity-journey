# TryHackMe — Wireshark: Packet Operations

**Path:** SOC Level 1 — Module 6: Network Traffic Analysis
**Date completed:** [04/08/2026]
**Room link:** [add room url]

---

## 🎯 What I Learned

- The Statistics menu options and what each reveals about a capture
- Name resolution (MAC, IP, port) and GeoIP mapping in Wireshark
- Capture filters vs Display filters — syntax and when each applies
- Comparison and logical operators for building display filters
- Protocol-specific filters: IP, TCP/UDP, HTTP, DNS
- Advanced filter functions: `contains`, `matches`, `in`, `upper`,
  `lower`, `string`

## 🧠 In My Own Words

### Statistics Menu — Getting the Big Picture First

Before diving into individual packets, the **Statistics** menu gives a
quick summary of a capture — helping form an investigation hypothesis
before manually digging through packets.

- **Resolved Addresses** — lists IPs and their resolved hostnames (pulled
  from DNS answers in the capture), letting an analyst quickly spot
  accessed resources
- **Protocol Hierarchy** — tree view of all protocols present, with packet
  counts/percentages — right-click still applies the "golden rule" filter
  trick from the Basics room
- **Conversations** — traffic between two specific endpoints, broken into
  five formats: Ethernet, IPv4, IPv6, TCP, UDP
- **Endpoints** — similar to Conversations, but shows **unique** values
  per protocol type rather than pairs. Supports resolving MAC addresses to
  manufacturer names (via the first 3 bytes / OUI) using the "Name
  resolution" toggle
- **IPv4 / IPv6 Statistics** — narrows stats to a specific IP version only
- **DNS** — breaks down DNS traffic by rcode, opcode, class, query type,
  and more
- **HTTP** — breaks down HTTP traffic by request/response codes and
  original requests

### Name Resolution & GeoIP

Beyond MAC resolution, Wireshark can also resolve **IP and port names**,
but this is **off by default** — enabled via Edit → Preferences → Name
Resolution. Once enabled, resolved names appear directly in the Packet
List pane and in Conversations/Endpoints views.

**GeoIP mapping** — also off by default, requires a **MaxMind GeoIP
database** to be downloaded and its path configured (Edit → Preferences →
Name Resolution → MaxMind database directories). Once set up, matched IPs
show geolocation info directly under their IP protocol details — useful
for quickly assessing whether traffic is going somewhere geographically
suspicious.

### Capture Filters vs Display Filters (the real distinction)

| | Capture Filters | Display Filters |
|---|---|---|
| Purpose | Save only specific traffic **during** capture | Narrow down **already captured** packets for viewing |
| Changeable mid-capture? | No — set before capturing | Yes — changeable anytime |
| Syntax | Different from display filters | Different from capture filters |

**Key practical point:** capture filters and display filters are **not
interchangeable syntax** — you can't use a display filter expression to
capture traffic or vice versa. Most analysts capture everything and rely
on display filters afterward; capture filters are for experienced use
where you're certain of exactly what you need (since anything not matching
the capture filter is **permanently missed**, unlike a display filter
which just hides — not discards — packets).

**Capture filter syntax example** (BPF-style):
```
tcp port 80
```
Built from: **Scope** (host/net/port/portrange), **Direction** (src/dst/
src or dst), **Protocol** (ether/ip/tcp/udp/etc.)

**Display filter syntax example:**
```
tcp.port == 80
```
Supports **3000+ protocols** — the official Display Filter Reference
documents all of them.

### Display Filter Operators

**Comparison operators:**

| English | C-like | Example |
|---|---|---|
| eq | == | `ip.src == 10.10.10.100` |
| ne | != | `ip.src != 10.10.10.100` |
| gt | > | `ip.ttl > 250` |
| lt | < | `ip.ttl < 10` |
| ge | >= | `ip.ttl >= 0xFA` |
| le | <= | `ip.ttl <= 0xA` |

*(Both decimal and hex values are supported.)*

**Logical operators:**

| English | C-like | Example |
|---|---|---|
| and | && | `(ip.src==A) AND (ip.src==B)` |
| or | \|\| | `(ip.src==A) OR (ip.src==B)` |
| not | ! | `!(ip.src == 10.10.10.222)` |

**Important tip:** avoid `!=` for negation — it's deprecated and can give
inconsistent results. Use `!(value)` style instead for reliability.

### Protocol-Specific Filters

**IP filters (Network layer):**
```
ip                          # all IP packets
ip.addr == 10.10.10.111       # any packet with this IP (either direction)
ip.addr == 10.10.10.0/24        # subnet match
ip.src == 10.10.10.111            # only packets FROM this IP
ip.dst == 10.10.10.111              # only packets TO this IP
```
**Key distinction:** `ip.addr` ignores direction; `ip.src`/`ip.dst` are
direction-specific.

**TCP/UDP filters (Transport layer):**
```
tcp.port == 80
udp.port == 53
tcp.srcport == 1234
udp.dstport == 5353
```

**HTTP/DNS filters (Application layer):**
```
http                                # all HTTP packets
http.response.code == 200             # specific response code
http.request.method == "GET"            # only GET requests
http.request.method == "POST"             # only POST requests
dns                                         # all DNS packets
dns.flags.response == 0                       # DNS requests only
dns.flags.response == 1                         # DNS responses only
dns.qry.type == 1                                 # DNS "A" record queries
```

### Display Filter Expressions (the built-in filter builder)

Since it's impossible to memorise every protocol field, Wireshark's
**Display Filter Expressions** menu (Analyse → Display Filter Expression)
shows every protocol's available fields, accepted value types, and
predefined values — a genuinely useful reference while building unfamiliar
filters.

### Advanced Filtering Functions

| Function | Type | Purpose | Example |
|---|---|---|---|
| `contains` | Comparison | Case-sensitive substring search within a field | `http.server contains "Apache"` |
| `matches` | Comparison | Regex pattern match (case-insensitive) | `http.host matches "\.(php\|html)"` |
| `in` | Set membership | Match against a set of values | `tcp.port in {80 443 8080}` |
| `upper` | Function | Convert string to uppercase before matching | `upper(http.server) contains "APACHE"` |
| `lower` | Function | Convert string to lowercase before matching | `lower(http.server) contains "apache"` |
| `string` | Function | Convert non-string value to string for pattern matching | `string(frame.number) matches "[13579]$"` |

## 🛠️ Key Terms Introduced

- Statistics menu: Resolved Addresses, Protocol Hierarchy, Conversations,
  Endpoints
- Name resolution (MAC/IP/Port), GeoIP mapping (MaxMind)
- Capture filter vs Display filter (BPF syntax vs Wireshark filter syntax)
- Advanced filter functions: contains, matches, in, upper, lower, string

## ❓ Questions I Had / Things to Revisit

- Want to set up the MaxMind GeoIP database myself and test it on a sample
  capture with foreign IPs
- Want practice building a few `matches` regex filters from scratch — this
  feels like the trickiest one to get comfortable with
- Curious how often capture filters are actually used in real SOC work vs
  just capturing everything and using display filters exclusively

## ✅ Self-Check

Could I explain this to someone else without notes? **Yes** — I can
explain the Statistics menu options, the capture vs display filter
distinction, build basic IP/TCP/HTTP/DNS filters, and use at least a
couple of the advanced functions confidently.

---

*This room turns Wireshark from "a tool I can navigate" into "a tool I can
actually query effectively" — the advanced filter functions especially
(contains, matches, in) feel like exactly what separates a fast, precise
investigation from manually scrolling through hundreds of packets.*
