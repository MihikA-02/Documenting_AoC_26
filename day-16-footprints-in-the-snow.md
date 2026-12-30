# Day 16: Footprints in the Snow

**Cybersecurity concepts learned:** SSH security, Brute-force detection, Log analysis, Log rotation

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material. *My experience* is from my own notes.

## 1. Lab Overview
**Room content.** SSH brute forcing and the evidence it leaves in Linux authentication logs.

## 2. Learning Objectives
Search rotated logs, identify targeted accounts and find successful logins.

## 3. Concepts and Technical Definitions
**SSH.** Encrypted protocol for remote login and command execution.

**Password and key authentication.** A password is a shared secret. Key authentication proves possession of a private key matching a public key on the server.

**Brute force.** Repeated guessing.

**Log rotation.** Older logs are renamed or compressed so files do not grow forever.

## 4. Tools and Technologies
**grep** searches lines, **awk** filters and processes fields, **cut** extracts fields. **Hydra** is a login guessing tool the room introduces; use it only with authorisation.

## 5. Commands and Syntax
```bash
grep -i "failed" /var/log/auth.log*
awk '/Accepted/' /var/log/auth.log*
grep -ohE "from [0-9.]+" /var/log/auth.log* | sort | uniq -c | sort -rn
```
`-i` ignores case. awk prints lines matching the pattern. `-o` prints only the match, `-h` hides filenames and `-E` enables extended patterns. `uniq -c` counts adjacent repeats, so sort first. The last line counts all "from" addresses, successful ones included. Compressed `.gz` files need `zgrep`.

## 6. Practical Methodology
1. Search current and rotated logs.
2. Count failures and find the source.
3. List targeted usernames, allowing for differing line formats.
4. Check `/etc/passwd` for which exist.
5. Look for accepted logins.

## 7. Important Technical Points
**Extra context** (may go beyond the room).

Defences: key authentication, disabled password and root login, rate limiting tools such as fail2ban and restricted network access.

## 8. Findings and Observations
**Room content.** An internal address made many failed attempts and later had accepted logins. Logs show that authentication worked, not what happened next.

**My experience.** On my own Kali machine I ran `hydra -l username -P passwords.txt ssh://server_ip`. It failed because `passwords.txt` could not be found.

## 9. Challenges and Troubleshooting
**My experience.** Locating the password list and getting the file path right.

**Extra context.** Use `pwd` and `ls` to check the current folder, and give the wordlist’s full path. On Kali, `rockyou.txt` is often shipped compressed in `/usr/share/wordlists/`. Test only systems you are authorised to test.

## 10. Key Takeaways
**My takeaway.** Correct syntax is not enough: required files and paths must exist. `-l`/`-L` take a username or username file; `-p`/`-P` a password or password file.

## 11. Important Keywords
- **auth.log:** authentication log on Debian-based systems.
- **Public key:** shareable half of a key pair.
- **Lateral movement:** moving between internal systems.

## 12. Further Learning
journalctl, SIEM rules for failed logins and SSH hardening.
