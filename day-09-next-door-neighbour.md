# Day 9: Next Door Neighbour

**Cybersecurity concepts learned:** IDOR, Broken access control, Authentication, Authorisation, Base64 encoding

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material.

## 1. Lab Overview
**Room content.** A subscriber portal where changing an identifier in the URL shows another person's record, first as a plain number and then Base64 encoded.

## 2. Learning Objectives
Recognise IDOR, separate authentication from authorisation and encoding from encryption.

## 3. Concepts and Technical Definitions
**Authentication** proves who you are. **Authorisation** decides what you may access.

**IDOR.** The application uses a user-supplied reference to fetch an object without checking the requester's right to it. It is a form of broken access control.

**Encoding.** A reversible change of format with no key. Base64 is one.

**Encryption.** Protects data using a key.

## 4. Tools and Technologies
**Browser** to edit the URL. **A Base64 encoder/decoder** converts values. **Extra context:** Burp Suite or ffuf can repeat requests in authorised tests.

## 5. Commands and Syntax
```bash
echo -n "10" | base64
echo "MTA=" | base64 -d
```
`-n` stops echo adding a newline, which would change the result. `-d` decodes. The outputs are `MTA=` and `10`.

## 6. Practical Methodology
1. Log in and note your own reference.
2. Change it and see whether another record loads.
3. When encoded, decode, edit and re-encode to test whether the protection is real.

## 7. Important Technical Points
**Extra context.** The fix is a server-side check on every request that the object belongs to the user or their role permits it. Random identifiers make guessing harder but do not replace that check.

## 8. Findings and Observations
**Room content.** The portal checked login but not ownership, exposing private details and notes. Encoding changed nothing.

## 9. Important Keywords
- **Object reference:** value identifying a record.
- **Horizontal escalation:** reaching another user's data at the same level.
- **Parameter tampering:** changing request values.

## 10. Further Learning
OWASP Broken Access Control, role-based access control and API authorisation.
