# Day 18: Homemade

**Cybersecurity concepts learned:** Living off the land, Encoded PowerShell, Sysmon, Persistence

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material. *My experience* is from my own notes.

## 1. Lab Overview
**Room content.** Investigating an attack that uses built-in Windows binaries, starting with a ClickFix lure.

## 2. Learning Objectives
Read process logs, decode a command and trace execution, download and persistence.

## 3. Concepts and Technical Definitions
**Living off the land.** Using legitimate installed tools for malicious purposes.

**LOLBin.** A trusted binary that can be abused.

**ClickFix.** Social engineering that persuades users to run a command themselves.

**Parent and child process.** A process that starts another is its parent; the chain shows how activity began.

**Persistence.** Keeping execution after logoff or restart.

## 4. Tools and Technologies
**Sysmon** is a Sysinternals service that writes detailed process and file events. **Event Viewer** reads them. **PowerShell** is a shell and scripting language. **certutil** manages certificates and can be abused to download. **schtasks** manages scheduled tasks.

## 5. Commands and Syntax
| Syntax | Meaning |
|---|---|
| `powershell -nop` | Do not load profiles |
| `-w hidden` | Hidden window |
| `-EncodedCommand <base64>` | Run a Base64 UTF-16LE command |
| `schtasks /query /v /fo list` | List tasks in detail |

```bash
echo "<base64>" | base64 -d | iconv -f UTF-16LE -t UTF-8
```
This decodes the text without running it. The first three rows are patterns to investigate, not commands to run.

## 6. Practical Methodology
1. Search Sysmon Event ID 1 for PowerShell and note its parent.
2. Decode the command.
3. Use the process ID to find child processes.
4. Identify the download and the scheduled task.
5. Record the file path and hash.

## 7. Important Technical Points
**Extra context** (may go beyond the room).

Sysmon must be installed and configured. Useful controls include script block logging, application control and alerts on unusual parent-child pairs. A hash unknown to reputation services is not proof that a file is safe.

## 8. Findings and Observations
**Room content.** Encoded PowerShell led to a certutil download and a deceptively named logon task running as SYSTEM.

**My experience.** This was one of my toughest rooms. Command decoding and CyberChef were confusing at first, but I gradually got the hang of them.

## 9. Challenges and Troubleshooting
**My experience.** Many new technical terms, choosing decoding operations and understanding what commands did.

**Extra context (common fixes).** Many matches: filter by time and parent process ID. Garbled decoding: check UTF-16LE.

**Extra context: CyberChef.** A web tool that chains operations into a recipe. For PowerShell’s encoded commands, use *From Base64*, then *Decode text* with UTF-16LE.

## 10. Key Takeaways
**My takeaway.** Understand what the input is, which transformation applies and what the output means.

## 11. Important Keywords
- **SYSTEM:** highly privileged Windows account.
- **IEX:** PowerShell alias that executes a string.
- **Fileless:** running mainly in memory.

## 12. Further Learning
LOLBAS, GTFOBins, the Pyramid of Pain and AMSI.
