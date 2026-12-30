# 🐧 OverTheWire Bandit

![Progress](https://img.shields.io/badge/levels_0--15-11_of_16_done-brightgreen)
[![Next](https://img.shields.io/badge/next-level_11-blue)](https://overthewire.org/wargames/bandit/bandit12.html)

Levels 0 to 10 complete as of 2026-12-30.

**[➡️ Open level 11](https://overthewire.org/wargames/bandit/bandit12.html)** · [My plan](../../PLAN.md#next-step) · [Progress log](../../PROGRESS.md) · [Linux cheat sheet](../../cheatsheets/linux-basics.md) · [Home](../../README.md)

> OverTheWire asks for no public walkthroughs, so these notes list only the concept and the tool. They have no passwords and no solution commands.

## Levels

Each level number opens the official page. OverTheWire names a page after the level you are trying to reach, so level 10 is on the "Level 11" page.

| Level | Status | Concept | Tool | Examples |
|---|---|---|---|---|
| [0](https://overthewire.org/wargames/bandit/bandit1.html) | ✅ | Logging in over SSH and reading a file | `ssh`, `cat` | [Open](../../cheatsheets/linux-basics.md#connect-with-ssh) |
| [1](https://overthewire.org/wargames/bandit/bandit2.html) | ✅ | Filenames that start with a dash | `cat` | [Open](../../cheatsheets/linux-basics.md#read-awkward-filenames-with-cat) |
| [2](https://overthewire.org/wargames/bandit/bandit3.html) | ✅ | Spaces in filenames | `cat` | [Open](../../cheatsheets/linux-basics.md#read-awkward-filenames-with-cat) |
| [3](https://overthewire.org/wargames/bandit/bandit4.html) | ✅ | Hidden files | `ls` | [Open](../../cheatsheets/linux-basics.md#list-files-with-ls) |
| [4](https://overthewire.org/wargames/bandit/bandit5.html) | ✅ | Identifying file types | `file` | [Open](../../cheatsheets/linux-basics.md#identify-a-file-with-file) |
| [5](https://overthewire.org/wargames/bandit/bandit6.html) | ✅ | Finding files by size and permissions | `find` | [Open](../../cheatsheets/linux-basics.md#search-for-files-with-find) |
| [6](https://overthewire.org/wargames/bandit/bandit7.html) | ✅ | Searching the whole system by owner, group and size, and hiding errors | `find` | [Open](../../cheatsheets/linux-basics.md#search-for-files-with-find) |
| [7](https://overthewire.org/wargames/bandit/bandit8.html) | ✅ | Searching text for a keyword | `grep` | [Open](../../cheatsheets/linux-basics.md#search-text-with-grep) |
| [8](https://overthewire.org/wargames/bandit/bandit9.html) | ✅ | Finding a line that occurs only once | `sort`, `uniq` | [Open](../../cheatsheets/linux-basics.md#find-unique-lines-with-sort-and-uniq) |
| [9](https://overthewire.org/wargames/bandit/bandit10.html) | ✅ | Readable strings in binary data | `strings` | [Open](../../cheatsheets/linux-basics.md#extract-readable-text-with-strings) |
| [10](https://overthewire.org/wargames/bandit/bandit11.html) | ✅ | Base64 decoding | `base64` | [Open](../../cheatsheets/linux-basics.md#decode-base64) |
| [11](https://overthewire.org/wargames/bandit/bandit12.html) | ➡️ Next | | | |
| [12](https://overthewire.org/wargames/bandit/bandit13.html) | ⬜ | | | |
| [13](https://overthewire.org/wargames/bandit/bandit14.html) | ⬜ | | | |
| [14](https://overthewire.org/wargames/bandit/bandit15.html) | ⬜ | | | |
| [15](https://overthewire.org/wargames/bandit/bandit16.html) | ⬜ | | | |

The concept and tool for levels 11 to 15 stay blank until I solve them.

## Test yourself

Answer out loud first, then click the question to check the concept.

<details>
<summary><b>Level 0:</b> What do you need to know to log in to a remote machine on a non-default port?</summary>

<br>

**Concept:** Logging in over SSH and reading a file<br>
**Tool:** `ssh`, `cat`<br>
**Explanation:** [generic examples in the cheat sheet](../../cheatsheets/linux-basics.md#connect-with-ssh)

</details>

<details>
<summary><b>Level 1:</b> Why might a command misread a filename that starts with a dash?</summary>

<br>

**Concept:** Filenames that start with a dash<br>
**Tool:** `cat`<br>
**Explanation:** [generic examples in the cheat sheet](../../cheatsheets/linux-basics.md#read-awkward-filenames-with-cat)

</details>

<details>
<summary><b>Level 2:</b> How does the shell treat a space in a filename?</summary>

<br>

**Concept:** Spaces in filenames<br>
**Tool:** `cat`<br>
**Explanation:** [generic examples in the cheat sheet](../../cheatsheets/linux-basics.md#read-awkward-filenames-with-cat)

</details>

<details>
<summary><b>Level 3:</b> What makes a file hidden on Linux?</summary>

<br>

**Concept:** Hidden files<br>
**Tool:** `ls`<br>
**Explanation:** [generic examples in the cheat sheet](../../cheatsheets/linux-basics.md#list-files-with-ls)

</details>

<details>
<summary><b>Level 4:</b> Why can't you trust a file's name or extension?</summary>

<br>

**Concept:** Identifying file types<br>
**Tool:** `file`<br>
**Explanation:** [generic examples in the cheat sheet](../../cheatsheets/linux-basics.md#identify-a-file-with-file)

</details>

<details>
<summary><b>Level 5:</b> How do you combine several conditions in one search?</summary>

<br>

**Concept:** Finding files by size and permissions<br>
**Tool:** `find`<br>
**Explanation:** [generic examples in the cheat sheet](../../cheatsheets/linux-basics.md#search-for-files-with-find)

</details>

<details>
<summary><b>Level 6:</b> Why does a system-wide search print so many errors, and where do they go?</summary>

<br>

**Concept:** Searching the whole system by owner, group and size, and hiding errors<br>
**Tool:** `find`<br>
**Explanation:** [generic examples in the cheat sheet](../../cheatsheets/linux-basics.md#search-for-files-with-find)

</details>

<details>
<summary><b>Level 7:</b> How do you pull one line out of a very large file?</summary>

<br>

**Concept:** Searching text for a keyword<br>
**Tool:** `grep`<br>
**Explanation:** [generic examples in the cheat sheet](../../cheatsheets/linux-basics.md#search-text-with-grep)

</details>

<details>
<summary><b>Level 8:</b> Why does the order of the lines matter when you look for unique ones?</summary>

<br>

**Concept:** Finding a line that occurs only once<br>
**Tool:** `sort`, `uniq`<br>
**Explanation:** [generic examples in the cheat sheet](../../cheatsheets/linux-basics.md#find-unique-lines-with-sort-and-uniq)

</details>

<details>
<summary><b>Level 9:</b> How do you find text inside a file that is mostly not text?</summary>

<br>

**Concept:** Readable strings in binary data<br>
**Tool:** `strings`<br>
**Explanation:** [generic examples in the cheat sheet](../../cheatsheets/linux-basics.md#extract-readable-text-with-strings)

</details>

<details>
<summary><b>Level 10:</b> Why is encoding not the same as encryption?</summary>

<br>

**Concept:** Base64 decoding<br>
**Tool:** `base64`<br>
**Explanation:** [generic examples in the cheat sheet](../../cheatsheets/linux-basics.md#decode-base64)

</details>
