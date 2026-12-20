# Bandit Levels 0–7

Date: 20 December 2026  
Progress: Levels 0–6 completed; Level 7 in progress

> Passwords are intentionally not included.

## Commands learned

| Command | What it does | Where I used it |
|---|---|---|
| `ssh bandit0@bandit.labs.overthewire.org -p 2220` | Connects to a remote Linux machine; `-p` selects the port | Level 0 |
| `ls` | Lists files in the current directory | Level 1 |
| `cat filename` | Prints a file's contents | Levels 1–4 |
| `cat "filename with spaces"` | Quotes a filename so spaces are not treated as argument separators | Level 2 |
| `ls -la` | Lists all files, including hidden files, with details | Level 3 |
| `cd directory` | Changes directory | Level 3 |
| `file ./-file*` | Identifies file types; `./` prevents filenames starting with `-` being treated as options | Level 4 |
| `find . -type f -size 1033c ! -executable` | Finds a non-executable regular file of exactly 1033 bytes | Level 5 |
| `find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null` | Searches the filesystem by owner, group and exact size while hiding permission errors | Level 6 |
| `grep "millionth" data.txt` | Searches for matching text inside a file | Level 7 |

## What each command taught me

### `ssh`

SSH gives me a terminal on a remote machine. I need to know the username, hostname and port.

### `ls` and `cat`

`ls` shows what is available. `cat` reads a file. Before opening files, I should inspect the directory properly, including hidden files with `ls -la`.

### Quoting filenames

Spaces separate arguments in the shell. Quoting a filename keeps it as one argument.

### `file`

`file` checks the actual type of data in a file. This is safer and faster than opening every file manually.

### `find`

`find` locates files using properties. The useful pattern is:

```bash
find [where] [conditions]
```

Examples:

- `-type f` — regular files only
- `-size 1033c` — exactly 1033 bytes
- `! -executable` — not executable
- `-user bandit7` — owned by a specific user
- `-group bandit6` — owned by a specific group
- `2>/dev/null` — hide error messages

The main lesson: use the clues to filter the filesystem instead of checking files one by one.

### `grep`

`grep` searches inside files. `find` locates files; `grep` locates text.

## Reflection

The biggest improvement so far is learning to narrow a search using evidence and command options instead of manually inspecting everything.
