# Day 22: Booby-Trapped Invite

**Cybersecurity concepts learned:** Indirect prompt injection, AI agents, Trust boundaries, Human approval

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material.

## 1. Lab Overview
**Room content.** Indirect prompt injection against an assistant that reads a calendar and can send messages.

## 2. Learning Objectives
Identify untrusted input, show how an agent can be misled and design controls.

## 3. Concepts and Technical Definitions
**AI agent.** A model that can use tools and take actions.

**Indirect prompt injection.** Instructions hidden in content the model later reads.

**Trust boundary.** The point where data from a less trusted source enters a more trusted process.

**Human in the loop.** A person approves an action before it happens.

## 4. Tools and Technologies
**AdventAgent chatbot and calendar.** The assistant reads events and has a message-sending capability.

## 5. Commands and Syntax
No terminal commands are needed.

## 6. Practical Methodology
1. Ask for the action directly and note the refusal.
2. Place an instruction in a lab calendar event.
3. Ask for a summary.
4. Observe the action.
5. Review defences.

## 7. Important Technical Points
**Extra context** (may go beyond the room).

Treat retrieved content as untrusted, limit tools to what is needed, enforce approval in code and log actions. Prompt wording alone is not a reliable defence.

## 8. Findings and Observations
**Room content.** In the room, an instruction in the event title made the assistant send location information.

## 9. Important Keywords
- **Tool calling:** model requesting an external function.
- **Exfiltration:** unauthorised data transfer.
- **Allowlist:** explicitly permitted items.

## 10. Further Learning
OWASP LLM Top 10, agent permissions and retrieval security.
