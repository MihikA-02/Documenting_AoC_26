# Day 21: Top of the Stairs

**Cybersecurity concepts learned:** Privilege escalation, SUID, CVE, Patch management

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material. *My experience* is from my own notes.

## 1. Lab Overview
**Room content.** Linux local privilege escalation through a vulnerable sudo version.

## 2. Learning Objectives
Enumerate privileges, match a version to a vulnerability and understand the fix.

## 3. Concepts and Technical Definitions
**Privilege escalation.** Gaining rights beyond those granted. Vertical means higher privilege; horizontal means another user's access.

**SUID.** A permission that runs a program with its owner's identity.

**CVE.** Identifier for a publicly recorded vulnerability.

**CVE-2025-32463.** A sudo chroot flaw, fixed upstream in 1.9.17p1, that could let a local user run code as root by controlling files used for name lookups.

## 4. Tools and Technologies
**sudo** runs commands as another user under policy. **find** locates files by attributes. **GCC** compiles C code. The room supplies the exploit for its lab.

## 5. Commands and Syntax
```bash
id
sudo -l
sudo --version
find / -perm -4000 -type f 2>/dev/null
```
`id` shows user and groups; `sudo -l` lists permitted commands. `-perm -4000` finds SUID files and `2>/dev/null` hides errors.

## 6. Practical Methodology
1. Check identity and groups.
2. List SUID files.
3. Check the sudo version.
4. Compare it with advisories.
5. Run the supplied proof in the lab and confirm the identity.

## 7. Important Technical Points
**Extra context** (may go beyond the room).

Distributions may backport fixes without changing the upstream version number, so check the vendor advisory. Patch promptly, and do not run exploits on systems without permission.

## 8. Findings and Observations
**Room content.** The lab's vulnerable sudo allowed a plain user to obtain a root shell. Also mentioned: Pwnkit and Baron Samedit as other local root flaws.

**My experience.** The main topic I noted in this room was CVEs.

## 9. Key Takeaways
**My takeaway.** CVE identifiers give a shared reference for known vulnerabilities, which helps research and remediation.

## 10. Important Keywords
- **root:** Linux superuser.
- **chroot:** changes a process's apparent root directory.
- **Least privilege:** only necessary access.

## 11. Further Learning
sudoers configuration, capabilities and LinPEAS.
