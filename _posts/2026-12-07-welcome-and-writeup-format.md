---
title: "Welcome: How My DFIR Writeups Are Structured"
date: 2026-12-07 00:00:00 +0000
categories: [Meta]
tags: [dfir, writeup-format]
description: What to expect from this blog and the structure every investigation writeup follows.
pin: true
---

Welcome to the blog. This is where I post my **digital forensics and incident response** writeups: challenge walkthroughs, lab investigations and notes on tools and techniques.

## Writeup structure

Each investigation follows the same layout so they are easy to skim:

| Section | What it covers |
| --- | --- |
| **Scenario** | The challenge brief and the evidence provided |
| **Tools** | What I used: Volatility, Autopsy, Wireshark, EZ Tools, and so on |
| **Questions & analysis** | Step-by-step answers, with commands and output |
| **Timeline** | What happened, in order |
| **IOCs** | Hashes, IPs, domains, file paths |
| **MITRE ATT&CK** | Techniques observed, mapped to IDs |
| **Lessons learned** | What worked, what didn't, what I'd hunt for next time |

## Example of a command block

```bash
# List processes from a memory image with Volatility 3
vol -f memdump.raw windows.pslist
vol -f memdump.raw windows.malfind --dump
```

```powershell
# Parse the MFT with Eric Zimmerman's MFTECmd
MFTECmd.exe -f 'C:\Evidence\$MFT' --csv C:\Out --csvf mft.csv
```

> Flags and answers to active challenges are never posted. Writeups go up only after a challenge retires.
{: .prompt-warning }

> Found a mistake or have a better approach? Open an issue on the blog's GitHub repository.
{: .prompt-tip }
