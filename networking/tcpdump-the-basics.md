# Tcpdump: The Basics

**Platform:** TryHackMe | **Path:** Cyber Security 101, Networking | **Difficulty:** Easy | **Time:** ~60 min

## Overview

Tcpdump is a command-line tool for capturing and reading network packets. It is built on the `libpcap` library, which a lot of other networking tools use too. The room covers how to save packets to a file, filter them down to what matters, and control how they are displayed.

I got to see protocols I'd only read about in the Networking rooms (ARP, DNS, ICMP, the TCP handshake) as actual packets.

## What I covered

### Basic capture
| Option | What it does |
|---|---|
| `-i INTERFACE` | Pick the interface to listen on (`-i any` for all) |
| `-w FILE` | Write packets to a `.pcap` file |
| `-r FILE` | Read packets from a file |
| `-c COUNT` | Stop after a set number of packets |
| `-n` / `-nn` | Don't resolve names / don't resolve names or ports |
| `-v`, `-vv`, `-vvv` | More verbose output |

Capturing live needs `sudo`. Reading a saved file doesn't.

### Filtering
- By host: `host`, `src host`, `dst host`
- By port: `port`, `src port`, `dst port`
- By protocol: `ip`, `ip6`, `tcp`, `udp`, `icmp`, `arp`
- Combine with `and`, `or`, `not`
- Pipe into `wc` to count matching packets

### Advanced filtering
- `greater LENGTH` and `less LENGTH` filter by packet size
- Header bytes use the pattern `proto[expr:size]`
- TCP flags use `tcp[tcpflags]`, for example:
  - `tcp[tcpflags] == tcp-syn` means ONLY SYN is set
  - `tcp[tcpflags] & tcp-syn != 0` means SYN is set, others may be too
- Filters with brackets or symbols need quotes

### Displaying packets
| Option | Shows |
|---|---|
| `-q` | Brief output |
| `-e` | Link-level header (MAC addresses) |
| `-A` | Packet data as ASCII |
| `-xx` | Packet data in hex |
| `-X` | Hex and ASCII together |

## Commands I'd reach for

```
sudo tcpdump -i any -nn port 53            # live DNS traffic, no lookups
tcpdump -r traffic.pcap -n arp             # only ARP packets from a file
tcpdump -r traffic.pcap -n -e arp          # same, with MAC addresses
tcpdump -r traffic.pcap -n greater 15000   # big packets only
tcpdump -r traffic.pcap "tcp[tcpflags] == tcp-syn" -n | wc -l
```

## Key takeaways

- Use `-n` to skip DNS lookups. It's faster and doesn't create extra traffic.
- The filter goes after the file name when reading with `-r`.
- "SYN only" and "at least SYN" are different filters. The `&` version is looser.
- `-A` only helps with plain text. For encrypted or compressed data, use hex.

## Connections to earlier rooms

- **ARP:** the "who has this IP" request is easy to spot with `arp` and `-e`.
- **DNS:** filtering port 53 shows the query and the reply.
- **ICMP:** echo requests and replies show ping, and "time exceeded" hints at traceroute.
- **TCP handshake:** SYN, SYN-ACK, ACK is visible once you filter on flags.

This is the same skill a SOC analyst uses on a pcap from an incident: filter a huge capture down to the few packets that tell the story.

## Still shaky / to revisit

- The binary AND and mask idea behind `tcp[tcpflags] & tcp-syn`. I get the pattern but not the maths yet.
- Redo one filter from each task on `traffic.pcap` from memory, with no notes.

## Next

Nmap: The Basics, then the Wireshark rooms to look at the same captures in a GUI.