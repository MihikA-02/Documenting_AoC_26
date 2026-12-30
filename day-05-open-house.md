# Day 5: Open House

**Cybersecurity concepts learned:** OSINT, Reconnaissance, Metadata, robots.txt, Data exposure

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material.

## 1. Lab Overview
**Room content.** An OSINT exercise on a fictional newspaper, combining a staff page, `robots.txt` and an archived PDF to profile a person.

## 2. Learning Objectives
Collect public information, read metadata, correlate clues and understand exposure.

## 3. Concepts and Technical Definitions
**OSINT.** Collecting and analysing publicly available information.

**Passive and active reconnaissance.** Passive work avoids interacting with the target’s systems. Visiting the target’s own site does touch its server, so it leaves logs.

**robots.txt.** A public file asking crawlers which paths to skip. It is a request, not access control, and can point readers to sensitive areas.

**Metadata.** Data about a file, such as author, software and dates. It often travels with the file unnoticed.

**Aggregation.** Harmless facts become useful when combined: a name, role, email format and username can support targeted phishing.

## 4. Tools and Technologies
**Browser** to read pages. **pdfinfo** (from Poppler) prints PDF properties. **ExifTool** reads and edits metadata in many file types.

## 5. Commands and Syntax
```bash
pdfinfo report.pdf
exiftool report.pdf
exiftool -Author report.pdf
exiftool -all= -o clean.pdf report.pdf
```
The first two print fields such as title, author, creator and dates. `-Author` shows one field. The last is **extra context**: `-all=` removes writable metadata and `-o` writes a new file. For PDFs, ExifTool’s removal is reversible, so it is not safe sanitisation on its own.

## 6. Practical Methodology
1. Review the staff page to learn names, roles and addresses.
2. Read `/robots.txt` to see excluded paths.
3. Open the archived document.
4. Inspect its metadata.
5. Match the author field against the staff list.

## 7. Important Technical Points
```text
User-agent: *
Disallow: /archive/
```
`User-agent: *` addresses all crawlers. `Disallow` asks them not to fetch that path. People and hostile tools can still open it.

## 8. Findings and Observations
**Room content.** A document’s author field linked a username to a staff member.

## 9. Important Keywords
- **Footprinting:** mapping a target’s exposure.
- **Crawler:** program that visits web pages automatically.
- **Sanitisation:** removing sensitive data before release.

## 10. Further Learning
Search operators, DNS records, certificate transparency and document sanitisation.
