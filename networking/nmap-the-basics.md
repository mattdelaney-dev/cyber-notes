# Nmap: The Basics

**Platform:** TryHackMe | **Path:** Cyber Security 101, Networking | **Difficulty:** Easy | **Time:** ~60 min

## Overview

Nmap is an open-source network scanner. It answers two questions: which devices are live on a network, and which services are listening on them. The room covers host discovery, port scanning, version and OS detection, timing, and saving results.

After Tcpdump, this one was good to pair with. I could see how scans show up as packets, which is how a defender would spot them.

## What I covered

### Host discovery
- Targets can be a range (`192.168.0.1-10`), a subnet (`192.168.0.1/24`) or a hostname.
- `-sn` is a ping scan: find live hosts without scanning ports.
- On a **local** network Nmap uses ARP requests. On a **remote** network (behind a router) it can't, so it sends ICMP echo, ICMP timestamp, and TCP packets to ports 443 and 80 instead.
- `-sL` lists the targets without scanning, which is handy for checking the target list first.
- Local scans also show MAC addresses, so you can guess the device vendor.

### Port scanning
| Option | What it does |
|---|---|
| `-sT` | TCP connect scan: completes the three-way handshake |
| `-sS` | SYN ("stealth") scan: sends SYN, never completes the handshake |
| `-sU` | UDP scan |
| `-F` | Fast mode: top 100 ports (default is top 1000) |
| `-p1-1023`, `-p-` | A port range / all 65,535 ports |
| `-Pn` | Treat every host as online (skip host discovery) |

### Version and OS detection
- `-sV` detects service versions, `-O` guesses the OS, `-A` turns on both plus more.
- OS detection is an educated guess, not exact.
- `-sV` sends extra probes, so it's slower. Adding `-n` skips DNS lookups if it hangs.

### Timing
- Templates `-T0` to `-T5`: paranoid, sneaky, polite, normal, aggressive, insane.
- The slowest templates took hours in the lab. The default finished in a fraction of a second.
- Finer control: `--min-rate`, `--max-rate`, `--min-parallelism`, `--max-parallelism`, `--host-timeout`.
- Going slower can avoid triggering an IDS, but takes much longer.

### Output
- `-v` / `-vv` for more progress detail, `-d` for debugging.
- Save results with `-oN` (normal), `-oX` (XML), `-oG` (grep-able) or `-oA` (all three).

## Commands I'd reach for

```
sudo nmap -sn 192.168.0.0/24                 # who's online on this network
sudo nmap -sS -F 10.10.10.10                 # quick SYN scan of top 100 ports
sudo nmap -sS -sV -n 10.10.10.10             # services and versions, no DNS lookups
sudo nmap -sS -p- 10.10.10.10 -oA fullscan   # all ports, save in every format
```

## Key takeaways

- Nmap needs root (or `sudo`) for its best scans. Crafting raw packets such as a SYN needs privileges, so as a normal user the default scan type changes.
- SYN scans leave fewer logs because the connection never completes, but they aren't invisible.
- `-sn` is quieter than a port scan, but it doesn't tell you what services are running.
- Always confirm the targets before scanning, and only scan systems I have permission to scan.

## Connections to earlier rooms

- **TCP three-way handshake:** the difference between `-sT` and `-sS` only makes sense once you've seen the handshake.
- **ARP / ICMP:** host discovery uses both, which I'd seen in the Networking rooms.
- **Tcpdump / Wireshark:** the room's screenshots show Nmap's packets. A SOC analyst would look for patterns like many SYNs to many ports from one source, or a flood of RST replies.

## Still shaky / to revisit

- When to use `-Pn` and why a host can look "down" when it isn't.
- Which timing template is realistic against a real IDS.
- Redo a few scans on the lab machine from memory with no notes.

## Next

The rest of the Network Security module: more Nmap rooms, then Wireshark.