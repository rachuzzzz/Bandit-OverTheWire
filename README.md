# Bandit OverTheWire - Progress Documentation

## Overview
This repository tracks my progress through the [Bandit wargame challenges](https://overthewire.org/wargames/bandit/), including passwords, concepts learned, and command syntax.

**Current Progress:** Level 8 completed ✅

---

## 🔐 Level Progress

### Level 0 → Level 1: SSH Connection
**Password:** `ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If`

#### 🎯 Concept: Secure Shell (SSH)
- SSH is the successor to telnet
- **Key difference:** Telnet sent passwords/usernames as plaintext over the network
- SSH encrypts all data transmission for security

#### 💻 Syntax
```bash
ssh -l <username> <url> -p <port>
ssh <username>@<hostname> -p <port>
```

---

### Level 1 → Level 2: Basic File Reading
**Password:** `263JGJPfgU6LtdEvgfWU1XP5yac29mFx`

#### 🎯 Concept: cat Command
The `cat` (concatenate) command is used to:
- View contents of a file
- Combine multiple files
- Redirect or copy file contents

#### 💻 Common Usage
```bash
cat filename           # Read a file
cat -                  # Read from standard input (stdin)
cat ./file             # Read file in current directory
cat -- filename        # Treat filename literally (useful for special characters)
```

---

### Level 2 → Level 3: Files with Spaces
**Password:** `MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx`

#### 🎯 Concept: Handling Filenames with Spaces
When filenames contain spaces, wrap them in quotes to treat as single argument.

#### 💻 Syntax
```bash
cat "filename with spaces"
cat "./spaces in this filename"
```

---

### Level 3 → Level 4: Hidden Files
**Password:** `2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ`

#### 🎯 Concept: Hidden Files and Directories
- Files starting with `.` are hidden in Unix/Linux
- Use `ls -la` to show hidden files
- Access hidden files normally once you know their names

#### 💻 Commands
```bash
ls -la                 # List all files including hidden ones
cat .hidden            # Read a hidden file
```

---

### Level 4 → Level 5: File Type Detection
**Password:** `4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw`

#### 🎯 Concept: file Command
The `file` command identifies file types regardless of extension.

#### 💻 Syntax
```bash
file filename          # Check single file type
file ./*               # Check all files in current directory
```

**Use Case:** Find human-readable files among binary files.

---

### Level 5 → Level 6: Advanced File Search
**Password:** `HWasnPhtq9AVKe0dmk45nxy20cvUa6EG`

#### 🎯 Concept: find Command with Multiple Criteria
Search for files matching specific criteria like size, type, and permissions.

#### 💻 Syntax
```bash
find . -type f -size 1033c -print
```

#### Parameters Explained
- `.` - Search current directory
- `-type f` - Only regular files (not directories)
- `-size 1033c` - Exactly 1033 bytes (c = characters/bytes)
- `-print` - Display matched paths (optional, default behavior)

---

### Level 6 → Level 7: System-wide File Search
**Password:** `morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj`

#### 🎯 Concept: Advanced find with Ownership and Permissions
Search across the entire system with specific user/group ownership.

#### 💻 Syntax
```bash
find / -user <username> -group <groupname> -size <size> 2>/dev/null
```

#### Parameters
- `/` - Search from root directory
- `-user` - File owned by specific user
- `-group` - File owned by specific group
- `2>/dev/null` - Suppress error messages

---

### Level 7 → Level 8: Text Search and Filtering
**Password:** `dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc`

#### 🎯 Concept: grep Command
The `grep` command searches for patterns in text files and displays matching lines.

#### 💻 Syntax
```bash
grep "pattern" filename          # Basic search
grep -i "pattern" filename       # Case-insensitive search
grep -n "pattern" filename       # Show line numbers
grep -v "pattern" filename       # Show lines that DON'T match
```

#### 🎯 Challenge Solution
```bash
grep -i "millionth" data.txt
```

#### Explanation
- `grep` - Search command
- `-i` - Case-insensitive flag
- `"millionth"` - Search pattern (text to find)
- `data.txt` - File to search in

**Use Case:** Finding specific text in large files where manual reading isn't practical.

---

### Level 8 → Level 9: [Next Challenge]
**Password:** `[To be added]`

---

## 📚 Command Reference

| Command | Purpose | Key Options |
|---------|---------|-------------|
| `ssh` | Secure remote connection | `-l username`, `-p port` |
| `cat` | Read/display file contents | `--` for special filenames |
| `ls` | List directory contents | `-la` for hidden files |
| `file` | Identify file type | Works on any file |
| `find` | Search for files | `-type`, `-size`, `-user`, `-group` |
| `grep` | Search text patterns | `-i` (case-insensitive), `-n` (line numbers) |

---

## 💡 Tips and Best Practices

1. **Always read the level instructions carefully** - they contain hints
2. **Use `ls -la`** to see all files including hidden ones
3. **Check file types** with `file` command when unsure
4. **Handle special characters** in filenames with quotes or escape characters
5. **Redirect error output** with `2>/dev/null` when searching system-wide
6. **Use tab completion** to avoid typing long filenames

---

## 🎯 Next Steps

- [ ] Continue to Level 9
- [ ] Focus on text processing and filtering commands
- [ ] Learn about data encoding/decoding techniques
- [ ] Practice with network-related challenges

---

## 📊 Progress Tracker

```
Levels Completed: 8/34
Progress: ████████░░░░░░░░░░░░░░░░░░ 23.5%
```

---

*Last updated: November 2025*  
*Repository: Bandit OverTheWire Progress*
