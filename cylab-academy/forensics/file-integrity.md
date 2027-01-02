# File integrity and checksums

Study notes from solving **Verify** (Forensics, Easy, picoCTF 2024) on CyLab Security Academy.

> Concepts only. The examples below are my own, and there is no flag or solution.

## Key ideas

### A hash is a fingerprint of a file's contents

A hash function such as SHA-256 turns any amount of data into a short value of fixed length. The same contents always give the same hash, and a small change gives a completely different one:

| Contents | Start of the SHA-256 hash |
|---|---|
| `hello` | `5891b5b522d5df08...` |
| `hello!` | `c8a31cb076b21999...` |

I made these with `echo "hello" | sha256sum`. `echo` adds a line break, which is part of the contents, so hashing `hello` without it gives a different result.

The hash depends only on the contents. Renaming a file does not change it.

### Checking a file

Calculate the file's hash and compare it with the expected one. `sha256sum` can do both:

```bash
sha256sum a.txt              # print the hash of a file
sha256sum a.txt > sums.txt   # save it
sha256sum -c sums.txt        # check it later: prints "a.txt: OK"
```

If the contents have changed, the last command prints `a.txt: FAILED`.

### A hash is only as trustworthy as its source

A matching hash shows that the file is the one the hash was made from. It does not show who made it. An attacker who can replace both the file and the published hash can make them match. A digital signature solves this, because it also needs the publisher's private key.

### Hashing is not encryption or encoding

| | Reversible? | Needs a key? |
|---|---|---|
| Encoding (Base64) | Yes | No |
| Encryption | Yes | Yes |
| Hashing (SHA-256) | No, by design | No |

## Why it matters in security

- **Forensics:** investigators hash evidence when they collect it, so they can show later that it has not changed.
- **Downloads:** a published checksum helps to detect a damaged or altered file.
- **Malware analysis:** analysts use hashes to identify and share known files.

## Test yourself

1. Does renaming a file change its hash? Why?
2. Why is a checksum on the same web page as the download weak protection against an attacker?
3. Why can't you recover a file from its hash?

[Forensics](README.md) · [Progress log](../../PROGRESS.md) · [Home](../../README.md)
