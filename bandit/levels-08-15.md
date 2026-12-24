# Bandit Levels 8–15

Date: 24 December 2026  
Progress: Levels 8–15 completed

> Passwords are intentionally not included.

## Commands learned

| Command | What it does | Where I used it |
|---|---|---|
| `sort data.txt \| uniq -u` | Sorts lines first, then prints only lines that occur once | Level 8 |
| `strings data.txt \| grep "="` | Extracts readable text from a binary file, then filters it | Level 9 |
| `base64 -d data.txt` | Decodes Base64-encoded text | Level 10 |
| `tr 'A-Za-z' 'N-ZA-Mn-za-m'` | Shifts letters by 13 places to reverse ROT13 | Level 11 |
| `xxd -r data.txt > data.bin` | Converts a hex dump back into binary data | Level 12 |
| `file data.bin` | Identifies the real file type before decompressing it | Level 12 |
| `gzip -d`, `bzip2 -d`, `tar -xf` | Decompresses or extracts each layer using the correct tool | Level 12 |
| `ssh -i sshkey.private bandit14@localhost -p 2220` | Logs in using a private key instead of a password | Level 13 |
| `nc localhost 30000` | Connects to a local TCP service | Level 14 |
| `openssl s_client -connect localhost:30001` | Connects to a local service protected with SSL/TLS | Level 15 |

## What each command taught me

### `sort` and `uniq`

`uniq` only compares neighbouring lines. Sorting first groups identical lines together, so `uniq -u` can find the one line that appears only once.

### `strings`

A binary file can still contain readable text. `strings` pulls that text out, and piping it into `grep` filters the noise.

### `base64 -d`

Base64 is encoding, not encryption. Anyone can decode it, so it hides data from casual reading but does not protect it.

### `tr` and ROT13

ROT13 replaces each letter with the letter 13 places away. Applying the same shift again reverses it. Like Base64, it is obfuscation, not real encryption.

### Hex dumps and compression layers

Level 12 was a chain: reverse the hex dump with `xxd -r`, check the file type with `file`, decompress or extract it, then repeat until the final text appeared. The lesson is to identify each layer before choosing the next tool instead of guessing.

### SSH private keys

A private key can replace a password for SSH login. The `-i` option tells SSH which identity file to use. Private keys must be protected like passwords.

### `nc` and local services

`nc` opens a TCP connection to a host and port. A service listening on `localhost` is only reachable from the same machine, which is why I had to connect from inside the Bandit system.

### `openssl s_client`

Some services require an encrypted SSL/TLS connection, so plain `nc` is not enough. `openssl s_client` makes that encrypted connection and lets me talk to the service.

## Reflection

Levels 8–15 moved me from finding files to processing data: sorting, filtering, decoding, decompressing, and connecting to services. The pattern is the same as before — identify what I am looking at, choose the right tool, and chain small commands together with pipes.
