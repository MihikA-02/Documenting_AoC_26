# Day 13: Neighbourhood Watch

**Cybersecurity concepts learned:** SOC triage, SIEM, Event correlation, False positives, Escalation

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material. *My experience* is from my own notes.

## 1. Lab Overview
**Room content.** A small Security Operations Centre (SOC) exercise: review an alert queue, correlate events and hand one lead on for investigation.

## 2. Learning Objectives
Triage alerts, use context and write an evidence-based escalation.

## 3. Concepts and Technical Definitions
**Log.** A recorded entry of activity on a device or application.

**Event, alert, incident.** An event is something that happened. A detection rule raises an alert on selected events. An incident is a problem confirmed by analysis.

**SIEM.** A platform that collects logs from many sources, makes them searchable and applies detection rules.

**Triage.** Deciding quickly which alerts to close, investigate or escalate.

**False positive.** An alert for activity that turns out to be acceptable.

**Correlation.** Connecting separate events by time, host or destination to see a sequence.

## 4. Tools and Technologies
**SOC investigation console.** The room's interface showing alerts, a controller timeline and a maintenance schedule. A SIEM supports the analyst; it does not decide what is true.

## 5. Commands and Syntax
No terminal commands are needed.

## 6. Practical Methodology
1. Read the alert, to know what triggered it.
2. Check the maintenance schedule, to learn what is expected.
3. Compare related events and timing.
4. Close the expected alert and escalate the unexplained one.
5. Write known facts separately from open questions.

## 7. Important Technical Points
**Extra context** (may go beyond the room).

A good hand-off states what happened, when, which system, why it matters and what is not proven.

## 8. Findings and Observations
**Room content.** A generator alert matched scheduled work. Repeated contact with an unapproved destination, followed by a stopped heartbeat, was escalated. The cause stayed unknown.

**My experience.** I pinned relevant log entries and compared them to find the answer.

## 9. Challenges and Troubleshooting
**My experience.** Working out which entries were relevant and comparing several instead of relying on one.

**Extra context (common fixes).** Too much noise: narrow by host and time window. Unsure: escalate with your reasoning instead of guessing a cause.

## 10. Key Takeaways
**My takeaway.** Pinning and correlating entries makes an investigation clearer.

## 11. Important Keywords
- **Heartbeat:** regular signal showing a system is alive.
- **Escalation:** passing a case to the next responder.
- **Baseline:** what normal looks like.

## 12. Further Learning
Incident response lifecycle, detection rules, MITRE ATT&CK and alert tuning.
