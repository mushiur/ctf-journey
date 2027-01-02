# 🚩 CTF Journey

[![Bandit](https://img.shields.io/badge/Bandit-levels_0--10_done-brightgreen)](overthewire/bandit/README.md)
[![CyLab](https://img.shields.io/badge/CyLab-4_of_14-brightgreen)](cylab-academy/)
[![Live events](https://img.shields.io/badge/Live_events-0-lightgrey)](events/)
[![Next](https://img.shields.io/badge/Next-hashcrack-blue)](PLAN.md#next-step)

My public log of learning Capture the Flag (CTF) from scratch. I started on 2026-12-24 as a beginner.

**[➡️ My next step](PLAN.md#next-step)** · **[📈 Progress log](PROGRESS.md)** · **[🗺️ Full plan](PLAN.md)** · **[🧠 Bandit self-test](overthewire/bandit/README.md#test-yourself)**

## About me

| | |
|---|---|
| **Name** | Md. Mushiur Rahman |
| **Background** | Senior Test Automation Engineer, now learning cybersecurity |
| **Goal** | A PhD in cybersecurity |
| **Contact** | [github.com/mushiur](https://github.com/mushiur) |

## Where I am

As of 2027-01-02:

| Track | Progress | Done | Notes |
|---|---|---|---|
| [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) | `███████░░░` | 11 of 16 levels (0 to 15) | [Open](overthewire/bandit/README.md) |
| [CyLab Security Academy](https://cylabacademy.org/) | `███░░░░░░░` | 4 of 14 challenges | [Open](cylab-academy/) |
| Live events | `░░░░░░░░░░` | 0 of 1 | [Open](events/) |
| Write-ups | `░░░░░░░░░░` | 0 of 5 | [Template](writeups/TEMPLATE.md) |

The totals are the targets in [my plan](PLAN.md). CyLab Security Academy was formerly picoCTF; my username there is `mushiur09`.

## Roadmap

```mermaid
flowchart LR
    A["Bandit 0 to 10<br/>Done"] --> B["Bandit 11 to 15<br/>Paused"]
    B --> C["CyLab<br/>6 categories<br/>Next"]
    C --> D["Live event"]
    D --> E["5 write-ups"]
    classDef done fill:#2da44e,color:#ffffff,stroke:#1a7f37
    classDef next fill:#0969da,color:#ffffff,stroke:#0550ae
    class A done
    class C next
```

## Explore

Click a section to open it.

<details>
<summary><b>🐧 Skills I have practised so far</b></summary>

<br>

| Skill | Tool | Reference |
|---|---|---|
| Logging in to a remote machine | `ssh` | [Examples](cheatsheets/linux-basics.md#connect-with-ssh) |
| Handling awkward and hidden filenames | `ls`, `cat` | [Examples](cheatsheets/linux-basics.md#read-awkward-filenames-with-cat) |
| Identifying what a file really is | `file` | [Examples](cheatsheets/linux-basics.md#identify-a-file-with-file) |
| Finding files by size, owner and permissions | `find` | [Examples](cheatsheets/linux-basics.md#search-for-files-with-find) |
| Searching text | `grep` | [Examples](cheatsheets/linux-basics.md#search-text-with-grep) |
| Finding unique lines | `sort`, `uniq` | [Examples](cheatsheets/linux-basics.md#find-unique-lines-with-sort-and-uniq) |
| Extracting readable text from binary data | `strings` | [Examples](cheatsheets/linux-basics.md#extract-readable-text-with-strings) |
| Decoding Base64 | `base64` | [Examples](cheatsheets/linux-basics.md#decode-base64) |
| Binary operations and hexadecimal | Binary and hex arithmetic | [Notes](cylab-academy/general-skills/binary-operations.md) |
| Inspecting what a web page sends | Browser developer tools | [Notes](cylab-academy/web-exploitation/client-side-data.md) |
| Checking file integrity | SHA-256 hashes | [Notes](cylab-academy/forensics/file-integrity.md) |
| Recognising encodings and simple ciphers | Base64, hex, Caesar cipher | [Notes](cylab-academy/general-skills/encodings-and-simple-ciphers.md) |

</details>

<details>
<summary><b>🎯 CyLab categories</b></summary>

<br>

| Category | Solved | Planned |
|---|---|---|
| [General Skills](cylab-academy/general-skills/README.md) | 2 | 2 |
| [Web Exploitation](cylab-academy/web-exploitation/README.md) | 1 | 4 |
| [Forensics](cylab-academy/forensics/README.md) | 1 | 4 |
| [Cryptography](cylab-academy/cryptography/README.md) | 0 | 2 |
| [Reverse Engineering](cylab-academy/reverse-engineering/README.md) | 0 | 1 |
| [Binary Exploitation](cylab-academy/binary-exploitation/README.md) | 0 | 1 |

</details>

<details>
<summary><b>📁 What is in this repo</b></summary>

<br>

| Path | Contents |
|---|---|
| [PLAN.md](PLAN.md) | What I do next, and the roadmap |
| [PROGRESS.md](PROGRESS.md) | What I have completed, by date |
| [overthewire/bandit/](overthewire/bandit/README.md) | Concept and tool for each Bandit level |
| [cylab-academy/](cylab-academy/) | Solved challenges in six categories |
| [events/](events/) | Notes on live competitions |
| [cheatsheets/](cheatsheets/linux-basics.md) | Linux command reference |
| [writeups/](writeups/TEMPLATE.md) | Write-up template, and write-ups that may be public |

</details>

<details>
<summary><b>🔒 What I don't publish, and why</b></summary>

<br>

This repo contains no passwords, flags or keys.

- **OverTheWire** asks for no public walkthroughs, so my notes cover the concept and tool, not the solution.
- **CyLab Security Academy** treats sharing flags or revealing hints as cheating, so I keep my solutions private.
- **Event write-ups** appear here only after the event ends and if the organisers allow it.

</details>
