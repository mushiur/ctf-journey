# Linux basics

Generic examples of the commands I have used so far. All names and paths are made up.

## Connect with `ssh`

```bash
ssh alice@server.example.com            # default port, 22
ssh -p 2200 alice@server.example.com    # a different port
```

## List files with `ls`

```bash
ls -la    # -l: details (permissions, owner, size); -a: include hidden files
```

## Read awkward filenames with `cat`

| Filename | Command | Why |
|---|---|---|
| `-notes.txt` | `cat ./-notes.txt` | Without `./`, the leading dash looks like an option |
| `my notes.txt` | `cat "my notes.txt"` | Without quotes, the shell sees two filenames |
| `.settings` | `cat .settings` | A leading dot only hides the name from plain `ls` |

## Identify a file with `file`

```bash
file photo.jpg    # checks the contents, not the extension
file ./*          # every non-hidden file in this folder
```

## Search for files with `find`

| Test | Matches |
|---|---|
| `-type f` | Regular files only |
| `-size 500c` | Exactly 500 bytes (`c` means bytes) |
| `-size +10M` | Larger than 10 MiB |
| `-user alice` | Owned by user `alice` |
| `-group staff` | Belonging to group `staff` |
| `! -executable` | Not executable by you (`!` negates a test) |

Tests combine with "and":

```bash
find ~/projects -type f -size +10M ! -executable
```

Hide error messages such as "Permission denied":

```bash
find /etc -name "*.conf" 2>/dev/null    # 2> redirects the error stream
```

## Search text with `grep`

```bash
grep "error" app.log       # lines containing "error"
grep -i "error" app.log    # ignore upper and lower case
```

## Find unique lines with `sort` and `uniq`

```bash
sort names.txt | uniq -u    # lines that occur exactly once
```

`uniq` compares only neighbouring lines, so sort first.

## Extract readable text with `strings`

```bash
strings program.bin    # printable text inside a binary file
```

## Decode base64

```bash
echo "aGVsbG8=" | base64 -d    # prints: hello
base64 -d encoded.txt          # decode a file
```

Base64 is an encoding, not encryption: anyone can decode it without a key.
