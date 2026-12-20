# Linux `find` Command

Date: 20 December 2026

## What `find` does

`find` searches for files and directories using conditions such as name, type, size, owner, group, permissions and modification time.

Basic structure:

```bash
find [where-to-search] [conditions] [action]
```

## Examples from Bandit

Find a non-executable file of an exact size:

```bash
find . -type f -size 1033c ! -executable
```

Find a file by owner, group and size:

```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

## Useful options

| Option | Meaning |
|---|---|
| `-type f` | Regular files only |
| `-type d` | Directories only |
| `-name "*.log"` | Match a filename pattern |
| `-size 33c` | Exactly 33 bytes |
| `-size +1M` | Larger than 1 MB |
| `-user username` | Owned by a specific user |
| `-group groupname` | Owned by a specific group |
| `-perm 777` | Exact permission mode |
| `-mtime -1` | Modified within the last day |
| `! -executable` | Not executable |
| `2>/dev/null` | Hide error messages |

## How I should think when using `find`

1. Where should I search?
2. Am I looking for a file or a directory?
3. What properties do I know: name, size, owner, group, permissions or time?
4. Can I add more conditions to reduce false results?
5. Do I need to hide permission errors to see the result clearly?

## SOC use

In defensive security, `find` can help locate:

- suspicious files in temporary directories;
- hidden files;
- files owned by an unexpected user;
- executable files in unusual locations;
- recently modified files during an incident;
- log files that need investigation.

Example: find executable files modified in the last day under `/tmp`:

```bash
find /tmp -type f -executable -mtime -1 2>/dev/null
```
