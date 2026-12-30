# Day 8: Behind Every Door

**Cybersecurity concepts learned:** Web enumeration, Directory brute-forcing, Information disclosure, Secrets exposure

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material. *My experience* is from my own notes.

## 1. Lab Overview
**Room content.** Directory brute-forcing against a lab web server. It reveals paths that no page links to, including a login area and an exposed configuration file.

## 2. Learning Objectives
Enumerate web content, choose extensions and judge the impact of exposed files.

## 3. Concepts and Technical Definitions
**Enumeration.** Systematically listing what a target exposes.

**Directory brute-forcing.** Requesting many likely names from a wordlist and reading the responses. It finds only names that are tried.

**Unlinked content.** A file with no link to it is still reachable if the server serves it.

**Environment file.** A file holding settings, often database or application credentials. It should sit outside the web root.

## 4. Tools and Technologies
**Gobuster** sends requests for each wordlist entry and reports responses. It has modes for directories, DNS and virtual hosts, supports extensions and runs requests in parallel. **curl** transfers data from a URL and is used to fetch a finding.

## 5. Commands and Syntax
```bash
gobuster dir -u http://TARGET -w /usr/share/wordlists/dirb/common.txt
gobuster dir -u http://TARGET -w /usr/share/wordlists/dirb/common.txt -x env
curl http://TARGET/FILE
```
`dir` selects directory mode, `-u` sets the URL, `-w` the wordlist and `-x env` also tries each word ending in `.env`. Output lists path, status and size: 200 means content returned; 301 usually points to a directory.

## 6. Practical Methodology
1. Scan with a common wordlist to get a first map.
2. Scan again with an extension, since the first pass misses those files.
3. Request what was found to confirm it.
4. Use any lab credentials to show their impact.

## 7. Important Technical Points
**Extra context.** Scans are noisy and show in server logs. Only scan systems you are authorised to test. Defences: keep secrets outside the web root, deny dotfiles and config files, and rotate any exposed secret.

## 8. Findings and Observations
**Room content.** A readable configuration file disclosed credentials that opened the admin area.

**My experience.** I tried Gobuster on my own webpages, and almost everything returned `403 Forbidden`.

## 9. Challenges and Troubleshooting
**My experience.** Understanding why the paths were refused and how to interpret the responses.

**Extra context (common fixes).** Wordlist not found: check the path. Every path returns 200: filter by response size. Timeouts: lower threads with `-t`.

## 10. Key Takeaways
**My takeaway.** 403 means the server understood the request but refused access. A reported path is not necessarily accessible, or even proof that it exists.

## 11. Important Keywords
- **Web root:** folder the server publishes.
- **Wordlist:** candidate names.
- **Information disclosure:** revealing data that should be private.

## 12. Further Learning
ffuf, virtual host discovery and secrets management.
