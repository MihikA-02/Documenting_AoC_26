# Day 20: Casing the Joint

**Cybersecurity concepts learned:** Network reconnaissance, Port scanning, Service detection, Port knocking

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material. *My experience* is from my own notes.

## 1. Lab Overview
**Room content.** Network reconnaissance with TCP and UDP scans, source review and port knocking.

## 2. Learning Objectives
Discover services and interpret port states.

## 3. Concepts and Technical Definitions
**Port.** A number that directs traffic to a service.

**TCP and UDP.** TCP sets up a connection; UDP sends datagrams without one, so scans are often slower and less certain.

**Port states.** Open means a service accepts traffic, closed means none is listening, filtered means Nmap cannot tell because packets are blocked.

**Port knocking.** A firewall opens a port after a set sequence of attempts.

## 4. Tools and Technologies
**Nmap** discovers hosts, ports, service versions and more. **Netcat** opens raw TCP or UDP connections. A **browser** reads page source.

## 5. Commands and Syntax
```bash
nmap TARGET
nmap -p- TARGET
nmap -sV -v -p PORT TARGET
sudo nmap -sU -sV -p PORT TARGET
nmap -Pn -n -p PORT TARGET
nc TARGET PORT
```
Default scans cover 1000 common TCP ports. `-p-` covers 1 to 65535, `-sV` detects versions, `-v` shows progress, `-sU` scans UDP, `-Pn` skips host discovery and `-n` skips DNS. Replace TARGET and PORT with lab values.

## 6. Practical Methodology
1. Run a default scan, then all TCP ports.
2. Inspect web pages and their source.
3. Probe the noted UDP service.
4. Perform the discovered knock in order.
5. Rescan and connect.

## 7. Important Technical Points
**Extra context** (may go beyond the room).

Knocking hides a service but is not authentication, and an observer may replay it. Single scans may retry and are not an exact knock client. Scan only authorised hosts.

## 8. Findings and Observations
**Room content.** The full scan found more than the default. A source comment led to a UDP hint, and knocking changed a port from filtered to open.

**My experience.** I mixed up some Nmap options and used them for the wrong purposes.

## 9. Challenges and Troubleshooting
**My experience.** Remembering which argument does what, including filtering versus scanning options.

**Extra context (common fixes).** Slow version scan: use `-v` and wait. Knock fails: check order and timing.

## 10. Key Takeaways
**My takeaway.** Check what an option does before running the command.

## 11. Important Keywords
- **Banner:** text a service presents.
- **Enumeration:** listing details of a target.
- **Firewall:** traffic filtering control.

## 12. Further Learning
Nmap scripts, TCP handshakes, firewall rules and VPN access.
