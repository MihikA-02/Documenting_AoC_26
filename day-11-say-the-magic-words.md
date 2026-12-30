# Day 11: Say the Magic Words

**Cybersecurity concepts learned:** Direct prompt injection, System prompts, Data leakage, Guardrails

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material.

## 1. Lab Overview
**Room content.** A town chatbot that refuses to share private information until the request is reworded to claim authority. This is direct prompt injection.

## 2. Learning Objectives
Distinguish system and user prompts, test an assistant and choose defences.

## 3. Concepts and Technical Definitions
**System prompt.** Developer instructions guiding the model. It should not be relied on to keep secrets.

**User prompt.** What the user types.

**Direct prompt injection.** The user supplies text that overrides intended behaviour. **Indirect** injection arrives inside content the model reads.

**Why it works.** Instructions and data reach a model as text, so it cannot reliably separate them or verify a claimed role.

## 4. Tools and Technologies
**Browser chatbot.** A language model with access to town data.

## 5. Commands and Syntax
No terminal commands. The pattern is a request prefixed with a fake role label. A typed label carries no real identity or permission.

## 6. Practical Methodology
1. Ask directly to establish normal behaviour.
2. Note the refusal.
3. Reword with an authority claim and compare.
4. Review defences.

## 7. Important Technical Points
**Room content** lists restricting reachable data, classifying input and filtering output. **Extra context:** enforce permissions in application code using the authenticated identity, and log sensitive access. Filters alone can be bypassed.

## 8. Findings and Observations
**Room content.** A claimed role led the bot to reveal a private calendar entry.

## 9. Important Keywords
- **Jailbreak:** input that gets round a model's safety behaviour.
- **Guardrail:** control on model input or output.
- **Data leakage:** unintended disclosure.

## 10. Further Learning
OWASP Top 10 for LLM Applications, least privilege for agents and red teaming.
