# Day 1: Who’s Home?

**Cybersecurity concepts learned:** User accounts, Privilege, Windows security logs, Persistence, Containment

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material. *My practice* is left for you.

## 1. Lab Overview
**Room content.** The room is a Windows desktop on which one account should not exist. Emails, a notice board, account tools and the Security log provide the evidence. The context is incident response: after a phishing lure, defenders check whether someone has gained a foothold by creating or using an account.

## 2. Learning Objectives
- Understand Windows accounts and privilege levels.
- Find account-creation events in logs.
- Correlate technical evidence with business context.
- Contain a suspicious account.

## 3. Concepts and Technical Definitions
**User account.** An identity the operating system uses to decide who is acting and what they may do. Each has a unique security identifier (SID), so renaming an account does not change its identity.

**Groups and privilege.** Groups bundle permissions. Members of *Administrators* can install software, change security settings and manage other users, which makes an unexpected member a serious warning.

**Persistence.** Ways an attacker keeps access after the first entry. A new administrator account is one example: it still works after the original hole is closed.

**Least privilege.** Every account gets only the access its job needs. This limits the damage from any one compromise.

**Security auditing.** Windows records events such as account creation when auditing is enabled. Each event has a time, the account that acted and the account affected.

## 4. Tools and Technologies
**Event Viewer** is Windows’ built-in log reader. It reads logs such as Application, System and Security, and can filter by event ID, time and level. Here it shows when accounts were created and by whom.

**Local Users and Groups** is a management console for local accounts. It shows group membership and can disable accounts. It is not included in Windows Home editions.

## 5. Commands and Syntax
| Command | Meaning | Expected result |
|---|---|---|
| `eventvwr.msc` | Opens Event Viewer | Log tree; select Windows Logs, then Security |
| `lusrmgr.msc` | Opens Local Users and Groups | Users and Groups folders |

**Extra context**, PowerShell equivalent (run as administrator):
```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4720}
Get-LocalGroupMember -Group "Administrators"
```
`-FilterHashtable` filters at the source; `LogName` picks the log and `Id` the event type. The second command lists the group’s members.

## 6. Practical Methodology
1. Read the emails and notices, to learn which accounts are expected.
2. Filter the Security log for 4720, to see which accounts were created.
3. Compare creators and names with that context, to find the unexplained one.
4. Check its group membership, to judge the impact.
5. Disable it. Disabling stops logons while keeping the evidence, which deletion would damage.

## 7. Important Technical Points
| Event ID | Meaning (4624 onward is extra context) |
|---|---|
| 4720 | Account created |
| 4624 / 4625 | Successful / failed logon |
| 4732 | Member added to a local security group |
| 4725 | Account disabled |

## 8. Findings and Observations
**Room content.** One newly created administrator account had no supporting explanation. A phishing-style email with an outside link was also present. Both are worth recording, but their presence together does not by itself prove one caused the other.

## 9. Important Keywords
- **IOC:** evidence suggesting compromise.
- **Containment:** limiting further damage.
- **SID:** unique identifier of a Windows security principal.

## 10. Further Learning
Logon types, Active Directory accounts, Sysmon, and MITRE ATT&CK T1136 (Create Account).
