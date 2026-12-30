# Day 2: Key Under the Mat

**Cybersecurity concepts learned:** Password security, Brute force, Credential stuffing, MFA, Password managers

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material.

## 1. Lab Overview
**Room content.** The room covers why passwords fail, with short exercises on breaking in, guessing from public posts and protecting an account. Passwords remain a very common way into systems.

## 2. Learning Objectives
- Judge password strength.
- Understand how personal information feeds guesses.
- Apply MFA and password managers.

## 3. Concepts and Technical Definitions
**Password strength.** How hard a password is to guess. Length and randomness matter most. A long but famous phrase is still weak, because attackers try known phrases.

**Dictionary attack.** Trying a list of likely passwords, often with variations such as added digits. It works because people choose predictably.

**Brute force.** Trying every combination. Each extra character multiplies the number of possibilities.

**Credential stuffing.** Replaying username and password pairs leaked from one site on others. It succeeds when people reuse passwords.

**OSINT.** Information gathered from public sources. Pet names, birth years and teams can become a targeted wordlist.

**MFA.** Requiring factors from different categories: something you know, have or are. A stolen password alone is then not enough. Phishing-resistant methods such as security keys are stronger than SMS codes (extra context).

## 4. Tools and Technologies
**Password manager.** An encrypted vault that generates and stores a unique password per site, unlocked by a master password. It removes the need to reuse passwords, so the vault itself needs a strong master password and MFA.

**Authenticator app.** Generates short-lived codes from a shared secret and the current time.

## 5. Commands and Syntax
The room needs no terminal commands.

## 6. Practical Methodology
1. Compare weak and strong examples, to see which patterns fail.
2. Review a public profile as an attacker would, to see how guesses arise.
3. Apply MFA, to see how a second factor blocks a stolen password.

## 7. Important Technical Points
**Extra context.** Sites should store salted, slow password hashes (Argon2id, scrypt or bcrypt), never plain text. A **hash** is a one-way transformation; a **salt** is a unique random value that stops identical passwords producing identical hashes. Current NIST guidance favours length and screening against breached passwords over forced periodic changes.

| Weak habit | Why it fails |
|---|---|
| Keyboard pattern | Present in wordlists |
| Name plus year | Guessable from public data |
| Reuse | One leak opens many accounts |

## 8. Findings and Observations
**Room content.** Patterns and personal details make passwords predictable, and layered defences reduce the risk.

## 9. Important Keywords
- **Wordlist:** list of candidate guesses.
- **Entropy:** measure of unpredictability.
- **Passphrase:** password made of several words.

## 10. Further Learning
Passkeys, password spraying, rate limiting and account lockout.
