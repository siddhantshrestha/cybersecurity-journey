# Bandit Levels 18–20

Date: 26 December 2026
Progress: Levels 18–20 completed

> Passwords are intentionally not included.

## Commands learned

| Command | What it does | Where I used it |
|---|---|---|
| `ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme` | Runs a command over SSH without opening an interactive shell | Level 18 |
| `ls -la` | Lists files with permissions and owners | Level 19 |
| `./bandit20-do cat /etc/bandit_pass/bandit20` | Runs a command through a setuid helper program | Level 19 |
| `nc -l -p <port>` | Listens on a port for an incoming connection | Level 20 |
| `./suconnect <port>` | Connects to a listening port and checks the data it receives | Level 20 |

## What each command taught me

### Running a command over SSH

Level 18 closed the shell immediately on login. Adding a command to the SSH login (`cat readme`) runs that command directly, so I could read the file without needing an interactive shell.

### Setuid programs

In Level 19, a helper program owned by the next user had the setuid bit set, so it ran commands with that user's privileges. Checking permissions with `ls -la` showed me which program could read the next password file.

### Listening with netcat

Level 20 needed the reverse of earlier levels: instead of connecting to a service, I listened on a port with `nc -l -p <port>` and let the setuid program connect to me. Sending the current password to it returned the next one.

## Reflection

These levels moved from reading files to how programs run: remote commands over SSH, setuid privileges, and listening for connections instead of making them.
