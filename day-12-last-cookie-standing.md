# Day 12: Last Cookie Standing

**Cybersecurity concepts learned:** Race conditions, Concurrency, Atomic operations, Business logic flaws

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material. *My experience* is from my own notes.

## 1. Lab Overview
**Room content.** A portal allows one investigation token per report. Sending requests in parallel produces more than one.

## 2. Learning Objectives
Understand race conditions, test with parallel requests and identify fixes.

## 3. Concepts and Technical Definitions
**Concurrency.** Several operations in progress at once.

**Race condition.** The result depends on timing between operations.

**TOCTOU.** Time of check to time of use: state can change between checking and acting.

**Atomic operation.** Check and update happen as one indivisible step.

## 4. Tools and Technologies
**Browser Network tab** shows the request. **Burp Suite** is a web testing proxy; its **Repeater** resends edited requests and can send a group in parallel. **Python** can do the same with a thread pool; the room supplies a script.

## 5. Commands and Syntax
In Repeater: duplicate the request into a tab group, then choose **Send group (parallel)**.
```python
with ThreadPoolExecutor(max_workers=10) as ex:
    results = list(ex.map(lambda _: requests.post(URL), range(10)))
```
`max_workers` sets concurrent threads and `range(10)` the number of requests. This is a fragment: it needs imports, a lab URL and any session data. Check how many responses succeed.

## 6. Practical Methodology
1. Request one token and see the second refused.
2. Capture the POST request.
3. Send copies together so they overlap the check.
4. Compare responses and token history.

## 7. Important Technical Points
**409 Conflict** means the request clashes with current state. Fixes: transactions, locking, a unique database constraint and idempotency keys.

## 8. Findings and Observations
**Room content.** Parallel requests passed the check before the first update was recorded.

**My experience.** I worked on creating Python scripts.

## 9. Challenges and Troubleshooting
**My experience.** Understanding the script logic and turning instructions into working code.

**Extra context (common fixes).** All but one fail: check you used parallel mode and a fresh report. Authorisation errors: copy a current session.

## 10. Key Takeaways
**My takeaway.** Python can automate repetitive security tasks, and clear logic matters.

## 11. Important Keywords
- **Thread:** unit of execution.
- **Lock:** prevents simultaneous access.
- **Business logic flaw:** abuse of how rules are implemented.

## 12. Further Learning
Database isolation levels and limit-overrun attacks on coupons or balances.
