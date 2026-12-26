# OverTheWire: Bandit (Levels 0–15)

A step-by-step reference of the Linux commands, file-handling tricks, and networking concepts I learned while solving **Bandit Levels 0 through 15**.

> **Note:** In accordance with OverTheWire's fair-play rules, all actual level passwords and private SSH keys have been omitted from this repository.

---

## Level 0 → Level 1: SSH Basics & Reading Files
* **Goal:** Connect to the remote wargame server via SSH and read the `readme` file.
* **Commands:**
  ```bash
  ssh bandit0@bandit.labs.overthewire.org -p 2220
  ls
  cat readme
  ```
* **Key Takeaways:**
  * `ssh user@host -p <port>` opens an encrypted remote terminal session (`-p` specifies a custom port).
  * `ls` lists files in the current directory; `cat` prints file contents to the terminal.

---

## Level 1 → Level 2: Dashed Filenames (`-`)
* **Goal:** Read a file literally named `-`.
* **Command:**
  ```bash
  cat ./-
  ```
* **Key Takeaway:** Linux treats a standalone `-` as a command flag or standard input (`stdin`). Prefixing with `./` (current directory) forces `cat` to treat `-` as a file path.

---

## Level 2 → Level 3: Spaces in Filenames
* **Goal:** Read a file with spaces in its name (`--spaces in this filename--`).
* **Commands:**
  ```bash
  cat "./--spaces in this filename--"
  # OR using backslash escaping:
  cat ./--spaces\ in\ this\ filename--
  ```
* **Key Takeaway:** Spaces separate arguments in Bash. Wrap filenames with spaces in quotes (`"..."`) or escape each space with a backslash (`\`).

---

## Level 3 → Level 4: Hidden Files (Dotfiles)
* **Goal:** Find and read a hidden file inside the `inhere` directory.
* **Commands:**
  ```bash
  cd inhere
  ls -la
  cat .hidden
  ```
* **Key Takeaway:** Files starting with a dot (`.`) are hidden by default. `ls -la` reveals all hidden files (`-a`) along with permissions, owners, and byte sizes (`-l`).

---

## Level 4 → Level 5: Identifying Human-Readable Files
* **Goal:** Find the only human-readable file among multiple binary `data` files in `inhere`.
* **Commands:**
  ```bash
  cd inhere
  file ./*
  ```
* **Key Takeaway:** Linux relies on file headers ("magic bytes") rather than file extensions. `file ./*` checks every file safely (even those starting with `-`) and identifies `ASCII text` versus raw binary `data`.

---

## Level 5 → Level 6: Searching by File Properties (`find`)
* **Goal:** Locate a file nested inside `inhere` that is human-readable, `1033` bytes in size, and not executable.
* **Command:**
  ```bash
  find ~/inhere -type f -size 1033c ! -executable
  ```
* **Key Takeaways:**
  * `-type f`: Search only regular files (ignore directories).
  * `-size 1033c`: Match an exact size of 1033 bytes (`c` = bytes).
  * `! -executable`: The `!` operator negates any test, filtering out executable files.

---

## Level 6 → Level 7: Server-Wide Search & Error Redirection
* **Goal:** Find a `33`-byte file anywhere on the server owned by user `bandit7` and group `bandit6`.
* **Command:**
  ```bash
  find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
  ```
* **Key Takeaways:**
  * `/` searches from the root of the entire filesystem.
  * `-user` and `-group` match ownership by name (whereas `-uid` and `-gid` expect numeric IDs).
  * `2>/dev/null` redirects standard error (`stderr`, file descriptor `2`) into `/dev/null`, hiding hundreds of `"Permission denied"` messages.

---

## Level 7 → Level 8: Searching Inside Files (`grep`)
* **Goal:** Find the password stored next to the word `millionth` inside a massive `data.txt` file.
* **Command:**
  ```bash
  grep "millionth" data.txt
  ```
* **Key Takeaway:** `grep` searches line-by-line for a matching text pattern and prints only the matching line(s).

---

## Level 8 → Level 9: Sorting & Finding Unique Lines (`sort` | `uniq`)
* **Goal:** Find the single line in `data.txt` that appears only once.
* **Command:**
  ```bash
  sort data.txt | uniq -u
  ```
* **Key Takeaways:**
  * `uniq` only compares **adjacent** lines, so `sort` must always run first to group identical lines together.
  * The pipe (`|`) feeds the standard output of `sort` directly into `uniq -u` (`-u` prints only unique, non-repeated lines).

---

## Level 9 → Level 10: Extracting Strings from Binary Files (`strings`)
* **Goal:** Extract a human-readable string preceded by `=` signs from a binary `data.txt` file.
* **Command:**
  ```bash
  strings data.txt | grep "=="
  ```
* **Key Takeaway:** `strings` extracts sequences of printable characters out of raw binary files so they can be safely piped into `grep`.

---

## Level 10 → Level 11: Decoding Base64
* **Goal:** Decode Base64-encoded text in `data.txt`.
* **Command:**
  ```bash
  base64 -d data.txt
  ```
* **Key Takeaway:** Base64 is a reversible text-encoding scheme (not encryption); `-d` decodes it back into plain text.

---

## Level 11 → Level 12: ROT13 Character Substitution (`tr`)
* **Goal:** Decode text where all letters (`A-Z`, `a-z`) have been rotated by 13 positions.
* **Command:**
  ```bash
  cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
  ```
* **Key Takeaway:** `tr` (translate) maps characters from `SET1` to `SET2` position-by-position. Because the alphabet has 26 letters, shifting by 13 positions reverses ROT13.

---

## Level 12 → Level 13: Hexdumps & Multi-Layer Compression
* **Goal:** Convert an ASCII hexdump back to binary and unpack nested layers of `gzip`, `bzip2`, and `tar`.
* **Commands:**
  ```bash
  mktemp -d
  cd /tmp/<your_temp_dir>
  cp ~/data.txt .
  xxd -r data.txt > data.bin
  file data.bin
  # Repeat rename + extract based on `file` output:
  mv data.bin data.bin.gz && gzip -d data.bin.gz
  mv data.bin data.bin.bz2 && bzip2 -d data.bin.bz2
  tar -xf data.bin
  ```
* **Key Takeaways:**
  * `mktemp -d` creates a safe, writable temporary folder inside `/tmp` (since `/home/bandit12` is read-only).
  * `xxd -r` reverses a hexdump back into raw binary bytes; `>` saves output to a file.
  * `gzip -d` and `bzip2 -d` require `.gz` and `.bz2` file extensions before decompressing; `tar -xf` extracts archive containers (`-x` = extract, `-f` = file).

---

## Level 13 → Level 14: SSH Private Key Authentication
* **Goal:** Use `sshkey.private` to authenticate directly as `bandit14` without a password.
* **Commands (run on local machine):**
  ```bash
  nano bandit14.key
  chmod 600 bandit14.key
  ssh -i bandit14.key bandit14@bandit.labs.overthewire.org -p 2220
  cat /etc/bandit_pass/bandit14
  ```
* **Key Takeaways:**
  * `chmod 600` restricts file permissions to owner read/write only (`6 = 4+2`), which SSH strictly requires for private keys.
  * `ssh -i <keyfile>` authenticates using an identity file instead of a password.

---

## Level 14 → Level 15: Raw TCP Connections with Netcat (`nc`)
* **Goal:** Submit the `bandit14` password to port `30000` on `localhost`.
* **Command:**
  ```bash
  cat /etc/bandit_pass/bandit14 | nc localhost 30000
  ```
* **Key Takeaway:** `nc` (Netcat) opens a raw, unencrypted TCP connection to a host (`localhost` / `127.0.0.1`) and port (`30000`) to send and receive plaintext data.

---

## Level 15 → Level 16: Encrypted SSL/TLS Connections (`openssl s_client`)
* **Goal:** Submit the `bandit15` password over an SSL/TLS-encrypted connection to port `30001` on `localhost`.
* **Command:**
  ```bash
  openssl s_client -connect localhost:30001 -quiet
  ```
* **Key Takeaways:**
  * Unlike port `30000` (plaintext), port `30001` requires an SSL/TLS handshake before accepting data.
  * `openssl s_client` acts as an encrypted Netcat client; `-quiet` suppresses certificate dump output and prevents a leading capital `R` in passwords from triggering SSL renegotiation.
