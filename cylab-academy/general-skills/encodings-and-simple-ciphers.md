# Recognising encodings and simple ciphers

Study notes from solving **interencdec** (General Skills, Easy, picoCTF 2024) on CyLab Security Academy.

> Concepts only. The examples below are my own, and there is no flag or solution.

## Key ideas

### The characters are a clue

The same word, `cat`, in three common encodings:

| Encoding | Characters used | `cat` becomes |
|---|---|---|
| Binary | `0` and `1`, often in groups of 8 | `01100011 01100001 01110100` |
| Hexadecimal | `0-9` and `a-f` | `63 61 74` |
| Base64 | `A-Z`, `a-z`, `0-9`, `+`, `/`, sometimes `=` at the end | `Y2F0` |

This is a clue, not proof. Decode the text and check whether the result makes sense.

### Work one step at a time

Data can be transformed more than once. After each step, look at the output again and ask what it is now. Saving each result makes it easy to go back after a wrong guess.

### A Caesar cipher only shifts letters

Each letter moves a fixed number of places in the alphabet, and `z` wraps round to `a`. With a shift of 3, `meet me at noon` becomes `phhw ph dw qrrq`. Spaces stay the same, and so do the word lengths, so the text keeps its shape.

There are only 25 useful shifts, so you can try them all:

```python
def shift(text, key):
    result = ""
    for c in text:
        if c.islower():
            c = chr((ord(c) - ord("a") + key) % 26 + ord("a"))
        result += c
    return result

for key in range(26):
    print(key, shift("phhw ph dw qrrq", -key))  # key 3 prints: meet me at noon
```

## Why it matters in security

- Encoding the same data several times adds no security, because every step can be reversed without a key.
- A cipher with very few possible keys is weak, because an attacker can try them all. This is called a brute-force attack.
- Attackers sometimes put malicious scripts through several encodings to avoid detection, so analysts need to recognise and undo them.

## Test yourself

1. Which characters would make you suspect hexadecimal rather than Base64?
2. Why does encoding something twice not make it safer?
3. Why is a Caesar cipher easy to break?

[General Skills](README.md) · [Progress log](../../PROGRESS.md) · [Home](../../README.md)
