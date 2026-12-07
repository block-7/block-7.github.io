---
# Copy this file to _posts/YYYY-MM-DD-short-title.md and fill it in.
# Folders starting with "_" (like _templates) are not published.
title: "Platform – Challenge Name"
date: YYYY-MM-DD HH:MM:SS +0000
categories: [Writeups, Memory Forensics]   # max 2 levels: [Top, Sub]
tags: [volatility, windows, malware]       # lowercase
description: One-line summary shown in post previews.
# image:
#   path: /assets/img/posts/challenge-name/cover.png
#   alt: Cover image
---

## Scenario

> Paste or summarize the challenge brief here.

**Evidence provided:**

- `memdump.raw` (SHA256: `...`)
- `capture.pcap`

**Difficulty:** Easy | Medium | Hard

## Tools

- [Volatility 3](https://github.com/volatilityfoundation/volatility3)
- [Wireshark](https://www.wireshark.org/)
- [Eric Zimmerman's tools](https://ericzimmerman.github.io/)

## Analysis

### Q1. Question text here

Explain the approach first, then show the command and the relevant output.

```bash
vol -f memdump.raw windows.pstree
```

```text
PID   PPID  ImageFileName
...
```

**Answer:** `...`

<!-- Screenshots: put images in assets/img/posts/<challenge-name>/ and reference them like this:
![Process tree](/assets/img/posts/challenge-name/pstree.png){: .shadow }
-->

### Q2. Question text here

...

## Timeline

| Time (UTC) | Event | Source |
| --- | --- | --- |
| 2026-01-01 10:00 | Initial access via phishing attachment | Email logs |
| 2026-01-01 10:05 | Payload executed | Prefetch, Sysmon EID 1 |

## Indicators of Compromise

| Type | Value | Notes |
| --- | --- | --- |
| SHA256 | `...` | Dropper |
| IP | `...` | C2 server |
| Domain | `...` | |

## MITRE ATT&CK Mapping

| Tactic | Technique | ID |
| --- | --- | --- |
| Execution | User Execution: Malicious File | T1204.002 |
| Persistence | Registry Run Keys / Startup Folder | T1547.001 |

## Lessons Learned

- What worked well
- What I'd do differently
- Detection ideas (Sigma or KQL queries)
