# Day 14: The Pickpocket

**Cybersecurity concepts learned:** Malware, Infostealers, Ransomware, File hashes

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material.

## 1. Lab Overview
**Room content.** A malware awareness room with a lab demonstration of an infostealer reading saved browser logins.

## 2. Learning Objectives
Tell malware types apart, understand credential theft and apply countermeasures.

## 3. Concepts and Technical Definitions
**Malware.** Software built to harm or misuse a system.

**Virus and worm.** A virus attaches to files or programs and needs them to run; a worm spreads by itself.

**Trojan.** Malware posing as something useful.

**Ransomware.** Blocks access to data, usually by encryption, and demands payment.

**Infostealer.** Collects data such as passwords and cookies, then typically sends it to an attacker.

**Spyware and adware.** Spyware watches the user; adware pushes unwanted advertising.

**File hash.** A fixed-length fingerprint of a file's contents.

## 4. Tools and Technologies
**Lab machine and demo script** show what browser-stored credentials expose. The demo prints its results for teaching. **Hash utilities** such as sha256sum check file integrity.

## 5. Commands and Syntax
```bash
sha256sum installer.bin
```
`sha256sum` calculates the SHA-256 hash. Compare the whole output with the publisher's value. A mismatch means the file differs; a match does not prove the software is safe.

## 6. Practical Methodology
1. Compare malware types.
2. Run the room's demo only in the lab.
3. Review which saved data it could read.
4. Note how to reduce the risk.

## 7. Important Technical Points
**Extra context** (may go beyond the room).

Stolen session cookies can sometimes let an attacker reuse a logged-in session without the password. After an infection, clean or rebuild the device, revoke sessions and change passwords from a trusted one. Never run unknown samples on your own machine.

## 8. Findings and Observations
**Room content.** Saved browser logins can be read by malware running as the user. The room advises a password manager, MFA and care with downloads.

## 9. Important Keywords
- **Payload:** the part that does the harmful action.
- **Exfiltration:** moving data out.
- **Session cookie:** token that keeps you logged in.

## 10. Further Learning
Static and dynamic analysis, sandboxes and endpoint detection.
