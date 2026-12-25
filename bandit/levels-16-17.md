# Bandit Levels 16–17

Date: 25 December 2026  
Progress: Levels 16–17 completed

> Passwords and private keys are intentionally not included.

## Commands learned

| Command | What it does | Where I used it |
|---|---|---|
| `nmap localhost -p 31000-32000` | Scans a range of ports on the local machine to find open services | Level 16 |
| `openssl s_client -connect localhost:<port>` | Connects to a service that requires SSL/TLS | Level 16 |
| `diff passwords.old passwords.new` | Compares two files and shows the lines that changed | Level 17 |

## What each command taught me

### `nmap`

`nmap` finds open ports instead of guessing them. In Level 16, the correct service was somewhere in ports 31000–32000, and only some of those ports used SSL/TLS. Scanning first, then connecting to the right port, was the method.

### SSL/TLS services

A plain connection does not work on an SSL/TLS port. `openssl s_client` makes the encrypted connection so I can send data to the service and read its reply.

### `diff`

`diff` compares two files line by line. In Level 17, comparing the old and new password files showed the one line that had changed, instead of reading both files manually.

## Reflection

Level 16 taught me to discover services with `nmap` before connecting. Level 17 taught me to let `diff` find the change between two files instead of comparing them by eye.
