# Learning plan

**Goal:** build practical CTF skills from beginner level to support cybersecurity PhD applications.

[Overview](README.md) · [Progress log](PROGRESS.md)

## Next step

**➡️ Solve Bandit level 11: [open the challenge](https://overthewire.org/wargames/bandit/bandit12.html)**

(OverTheWire names each page after the level you are trying to reach, so level 11 is on the "Level 12" page.)

1. Log in as `bandit11` with the password you found in level 10.
2. Look at the file before reaching for a tool. What still looks normal, and what has changed?
3. Compare it with level 10. Is this the same kind of encoding?
4. Try for 30 minutes, then follow [If you are stuck](#if-you-are-stuck).
5. When it is solved, follow [After every challenge](#after-every-challenge).

## Roadmap

Work from top to bottom. The first unticked box is always the next step.

### Stage 1: Finish the Bandit basics (by 2027-01-03)

| Done | Level | Think about this first |
|---|---|---|
| ⬜ | [11](https://overthewire.org/wargames/bandit/bandit12.html) | What changed in the text, and what did not? |
| ⬜ | [12](https://overthewire.org/wargames/bandit/bandit13.html) | How can you tell what a file really is after each step? |
| ⬜ | [13](https://overthewire.org/wargames/bandit/bandit14.html) | How can you log in without a password? |
| ⬜ | [14](https://overthewire.org/wargames/bandit/bandit15.html) | How do you send text to a port? |
| ⬜ | [15](https://overthewire.org/wargames/bandit/bandit16.html) | What changes when the connection is encrypted? |

**Move on when** you can explain all five levels without looking at your notes.

### Stage 2: One category at a time (2027-01-04 to 2027-01-24)

Search for each name in the [CyLab challenge library](https://learn.cylabacademy.org/library) ([log in](https://learn.cylabacademy.org/login) first).

| Order | Category | Challenges | Log it in |
|---|---|---|---|
| 1 | General Skills | ⬜ binhexa<br>⬜ interencdec | [General Skills](cylab-academy/general-skills/README.md) |
| 2 | Web Exploitation | ⬜ WebDecode<br>⬜ Unminify<br>⬜ Cookie Monster Secret Recipe<br>⬜ IntroToBurp | [Web Exploitation](cylab-academy/web-exploitation/README.md) |
| 3 | Forensics | ⬜ Verify<br>⬜ CanYouSee<br>⬜ Scan Surprise<br>⬜ Secret of the Polyglot | [Forensics](cylab-academy/forensics/README.md) |
| 4 | Cryptography | ⬜ hashcrack<br>⬜ EVEN RSA CAN BE BROKEN??? | [Cryptography](cylab-academy/cryptography/README.md) |
| 5 | Reverse Engineering | ⬜ Flag Hunters | [Reverse Engineering](cylab-academy/reverse-engineering/README.md) |
| 6 | Binary Exploitation | ⬜ PIE TIME (the hardest one here) | [Binary Exploitation](cylab-academy/binary-exploitation/README.md) |

**Target by 2027-01-24:** at least one solve in every category, and all 14 challenges above if you can. If time is short, do one per category first.

### Stage 3: Enter a live event

UofTCTF 2027 is listed on [CTFtime](https://ctftime.org/event/3508) for **2027-01-09 00:00 UTC to 2027-01-11 00:00 UTC**, during Stage 2. As of 2027-01-01 the official site still shows only the 2026 event. See [my event notes](events/uoftctf-2027/README.md).

**No AI help during the event:** CTFtime says "LLM assistance will not be allowed."

- [ ] Check the [official site](https://ctf.uoftctf.org/) by 2027-01-07 to confirm the dates, rules and registration.
- [ ] Take part. If it does not run in January, pick another beginner-friendly event from [CTFtime](https://ctftime.org/).
- [ ] Record what I attempted and learned, even if I solve nothing.

### Stage 4: Show what I learned

- [ ] Write five short explanations in my own words, using the [write-up template](writeups/TEMPLATE.md) and following each platform's rules.

## How to work

Aim for five sessions a week, 45 to 60 minutes each.

### If you are stuck

1. Write down what you tried and what happened.
2. Reread the challenge page. Bandit pages list useful commands and reading material.
3. Check the [Linux cheat sheet](cheatsheets/linux-basics.md) or run `man <command>`.
4. Use the platform's own hints, or ask a mentor for a hint rather than the answer.
5. Once it is solved, close everything and do it again from memory.

### After every challenge

1. Save the password, flag and full solution in the `private/` folder on your PC only.
2. Add the concept and tool to the [Bandit notes](overthewire/bandit/README.md) or the CyLab category page.
3. Add a row to the [progress log](PROGRESS.md#log).
4. Change ⬜ to ✅ in this plan, and update [Next step](#next-step).
