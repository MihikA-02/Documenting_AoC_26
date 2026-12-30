# Day 3: Gone Phishing

**Cybersecurity concepts learned:** Phishing, Social engineering, Email analysis, Lookalike domains, Masked links

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material. *My experience* is from my own notes.

## 1. Lab Overview
**Room content.** A fake prize lure introduces phishing, followed by warning signs and a test that sorts messages. Phishing targets human judgement, so it can bypass otherwise sound technical controls.

## 2. Learning Objectives
- Recognise the stages of a phishing attempt.
- Identify red flags.
- Classify messages with reasons.

## 3. Concepts and Technical Definitions
**Phishing.** A deceptive message meant to make someone reveal information, pay money or run something.

**Social engineering.** Manipulating people rather than breaking software. Urgency, reward, fear and authority push people to act before checking.

**Attack flow.** The room describes target, bait, hook and payoff: choose a victim, offer something believable, get an action, then benefit.

**Spoofing and lookalike domains.** A display name can say anything. A lookalike domain swaps or drops characters so it passes a quick glance.

**Masked link.** The visible text differs from the real destination.

**Spearphishing and BEC (extra context).** Spearphishing is tailored to one target. Business email compromise impersonates a trusted party to redirect money or data.

## 4. Tools and Technologies
**Email client.** Shows sender details and lets you inspect links. **Browser developer tools** show a page’s elements and scripts; they are optional here and useful for seeing what a button does.

## 5. Commands and Syntax
No terminal commands. To inspect a link, hover over it (or long-press on a phone) and read the domain without opening it.

## 6. Practical Methodology
1. Check the real sender address, because display names are easy to fake.
2. Read the domain carefully.
3. Preview links before any click.
4. Note pressure and generic greetings.
5. Classify, and state the reason.

## 7. Important Technical Points
**Extra context.** **SPF** lists servers allowed to send for a domain. **DKIM** signs messages. **DMARC** checks alignment with the visible sender and sets a policy. None stops a lookalike domain the attacker owns.

In `https://bank.example.attacker.test/login`, the site is controlled by `attacker.test`, not the bank.

## 8. Findings and Observations
**Room content.** Sender, domain, link and tone together reveal many lures.

**My experience.** I first judged the sample delivery notification to be genuine. On a closer look, I saw that it had no customer ID. A recipient’s name alone did not prove it was legitimate.

## 9. Challenges and Troubleshooting
**My experience.** Telling a normal-looking delivery notification apart from phishing, and noticing subtle indicators.

**Extra context (common fixes).** Good grammar proves nothing. If unsure, contact the sender through a known separate channel. If you clicked, report it quickly and change exposed credentials from a trusted device.

## 10. Key Takeaways
**My takeaway.** A professional-looking or personalised email can still be malicious. I need to check sender, links, content and context together.

## 11. Important Keywords
- **Pretext:** invented story behind a request.
- **Smishing / vishing:** phishing by SMS / voice.
- **Credential harvesting:** collecting logins through fake pages.

## 12. Further Learning
Email header analysis, attachment analysis and phishing-resistant MFA.
