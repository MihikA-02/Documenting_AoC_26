# Day 4: /home Alone

**Cybersecurity concepts learned:** Linux shell, Filesystem navigation, File reading, Services

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material.

## 1. Lab Overview
**Room content.** An introduction to the Linux shell: moving around, reading files and inspecting the system. Many servers and security tools run on Linux.

## 2. Learning Objectives
Navigate the filesystem, read files, inspect services and identify the system.

## 3. Concepts and Technical Definitions
**Shell.** A program that reads commands and runs them. Bash is a common one.

**Filesystem hierarchy.** A single tree starting at `/`. `/home` holds user folders, `/etc` configuration and `/var/log` logs.

**Absolute and relative paths.** An absolute path starts at `/`; a relative one starts from the current directory.

**Service.** A long-running background program. On many distributions **systemd** manages services.

**Pipe.** `|` sends one command’s output into another, so small tools combine.

## 4. Tools and Technologies
**Bash** interprets commands. **systemctl** talks to systemd to view and control services. **less** pages through long text and supports `/` searching. **grep** prints lines matching a pattern.

## 5. Commands and Syntax
| Syntax | Purpose and options | Output |
|---|---|---|
| `ls -la [DIR]` | List; `-l` details, `-a` hidden files | Permissions, owner, size, name |
| `cd DIR` | Change directory; `cd ..` goes up | Usually none |
| `cat FILE` | Print a file | File contents |
| `less FILE` | Page through; `q` quits | One screen at a time |
| `hostname` | Show machine name | A name |
| `lsb_release -a` | `-a` shows all release details | Distributor and version |
| `systemctl status NAME` | Inspect a service | State and recent log lines |
| `grep -n "TEXT" FILE` | `-n` adds line numbers | Matching lines |

```bash
cat script.sh | less
grep -n "password" script.sh
```

## 6. Practical Methodology
1. List and change directories to learn the layout.
2. Identify the host and release, to know what you are on.
3. Check a service’s state.
4. Page or search through a script to find information.

## 7. Important Technical Points
**Extra context.** Files starting with `.` are hidden from plain `ls`. Permissions are read, write and execute for owner, group and others. `man COMMAND` opens the manual.

## 8. Findings and Observations
**Room content.** A script held a secret in readable text, so anyone able to read the file could get it.

## 9. Important Keywords
- **Daemon:** background service.
- **root:** the superuser.
- **stdout:** a command’s normal output.

## 10. Further Learning
Permissions, redirection, `find`, `journalctl` and shell scripting.
