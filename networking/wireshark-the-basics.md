# TryHackMe — Wireshark: The Basics

**Path:** Cyber Security 101 → Command Line / Network Analysis
**Room:** [Wireshark: The Basics](https://tryhackme.com/room/wiresharkthebasics)
**Status:** ✅ Completed
**Time:** ~30-45 min

---

## Overview

First proper hands-on room with Wireshark itself — tool overview, packet dissection through the OSI layers, navigating a large pcap, exporting embedded objects, and basic display filtering. Two files are used throughout: `http1.pcapng` (used in the room's own screenshots/demo) and `Exercise.pcapng` (the one you actually answer questions against).

## Task Breakdown

### Task 1 — Introduction
Just orienting which file is which — `Exercise.pcapng` is the one you work with for every question in the room.

### Task 2 — Tool Overview
- **Capture file comments** — Wireshark lets a pcap carry embedded metadata/notes, viewable via the properties dialog (bottom-left of the status bar). Good habit: always check this first on an unfamiliar capture, since analysts sometimes leave context here.
- **Capture file properties** — same dialog shows total packet count and a **SHA256 hash of the capture file itself**. That hash matters for evidence integrity — proves the file hasn't been tampered with since capture, which is genuinely relevant in real IR/forensics work, not just a trivia question.

### Task 3 — Packet Dissection
Core exercise: open one packet (via `Ctrl+G` — jump to packet number) and walk down through every OSI layer represented in the packet details pane:

| Layer | Where in Wireshark | What was found |
|---|---|---|
| Physical | **Frame** section | Arrival timestamp |
| Network (L3) | **Internet Protocol** section | TTL value |
| Transport (L4) | **Transmission Control Protocol** section | TCP payload size |
| Application (L7) | **Hypertext Transfer Protocol** section | e-tag value, markup language used |

This is the practical payoff of the OSI model rooms from earlier — each protocol genuinely nests inside the one below it in the actual packet structure, not just in a textbook diagram.

### Task 4 — Packet Navigation
Several different ways to dig into a large capture without manually scrolling:
- **`Ctrl+F`** — search for a specific string inside packet details (found an artist name this way)
- **`Ctrl+G`** — jump straight to a packet number
- **Packet comments** — same idea as the file-level comment in Task 2, but per-packet. View via **Edit → Packet Comment** if the comment is truncated in the details pane.
- **Exporting embedded objects two ways:**
  1. Manually: find the object in the packet bytes pane, right-click → export
  2. Properly: **File → Export Objects → HTTP** (or whichever protocol carried it) — pulls every transferred object out in one go, the correct method rather than fishing for them one at a time
- **Expert Info** (Analyze menu, or the icon at bottom-left of the status bar) — surfaces warnings/errors Wireshark's flagged automatically across the whole capture (1,636 warnings in this exercise) — a fast way to spot anomalies without manually reading every packet

### Task 5 — Packet Filtering
- **Right-click a protocol in the details pane → Apply as Filter** — auto-generates the correct filter syntax (e.g. right-clicking HTTP gives you the filter `http`) instead of needing to memorize filter syntax from scratch
- Display filter results show a packet count at the bottom-right of the status bar — quick way to gauge how much traffic matches
- **Follow TCP/HTTP Stream** — reconstructs a full back-and-forth conversation from the scattered individual packets, readable top to bottom like a transcript. This is how you extract something like sequential form data (`artist=1`, `artist=2`, `artist=3`) without manually piecing together dozens of packets in order.

---

## Key Takeaways
- The capture file's own SHA256 hash isn't a random detail — it's the evidence-integrity check any real investigation would care about
- Manually digging through a packet's layers (Task 3) versus right-click-filtering (Task 5) are both worth knowing — the first teaches you *where* things live in a packet, the second is the fast path once you already know what you're looking for
- **Export Objects** is the correct, repeatable way to pull files out of a capture — worth defaulting to this over manually right-clicking individual packet bytes
- Expert Info is a genuinely fast first-pass triage tool on an unfamiliar capture — check it before manually scrolling through thousands of packets

## Cross-References
- **Networking Concepts / Essentials / Core Protocols / Secure Protocols rooms** — this room is the first place those four rooms' theory (OSI layers, DHCP, HTTP, TLS) becomes something you're physically clicking through inside a real packet, not just reading about
- **Linux Shells / Command Line rooms** — MD5 hashing a file from the terminal (used here to verify an extracted JPEG) is the same command-line fluency those rooms were building
- **Home lab (Kali VM)** — Wireshark is pre-installed on Kali; worth capturing your own traffic (e.g. while doing a future room through the VPN) and applying these same techniques for real, not just on a provided exercise file